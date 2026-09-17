# Architecture

How the pieces fit together and why each is built the way it is.

> The in-repo [`docs/ARCHITECTURE.md`](https://github.com/esturisky7-ux/2048-ai/blob/main/docs/ARCHITECTURE.md)
> is the long-form reference, with the full table inventory and per-module
> detail. This page is the navigable overview.

- [The pipeline](#the-pipeline)
- [Module map](#module-map)
- [The bitboard](#the-bitboard)
- [Precomputed row tables](#precomputed-row-tables)
- [The n-tuple network](#the-n-tuple-network)
- [Multiprocessing and worker training](#multiprocessing-and-worker-training)
- [Checkpointing](#checkpointing)
- [The dashboard](#the-dashboard)
- [Dependency direction](#dependency-direction)
- [Design principles](#design-principles)

---

## The pipeline

Every move in training travels this path, roughly 12,000–15,000 times a second
per core:

```
                         2048 board
                              │
                              ▼
                     ┌─────────────────┐
                     │ bitboard engine │   engine/board.py
                     └─────────────────┘   one 64-bit int; a move is 4 table lookups
                              │
                              ▼
                    ┌───────────────────┐
                    │ agent chooses a   │  training/learner.py
                    │ move              │  argmax of  r(a) + V(afterstate(a))
                    └───────────────────┘
                              │
                              ▼
                        ┌──────────┐
                        │afterstate│      the board after the slide,
                        └──────────┘      before the game reacts
                              │
                              ▼
            ┌───────────────────────────────────┐
            │ environment spawns a random tile  │  engine/board.py: random_spawn()
            │ (90% a 2, 10% a 4, uniform cell)  │
            └───────────────────────────────────┘
                              │
                              ▼
                         next state
                              │
                              ▼
                     ┌─────────────────┐
                     │   TD update     │   training/learner.py
                     └─────────────────┘   V(s') ← V(s') + α·[r' + γ·V(s'') − V(s')]
                              │
                              ▼
                   ┌─────────────────────┐
                   │   n-tuple weights   │  training/ntuple.py
                   └─────────────────────┘  67M float32 in a memory-mapped file
                              │
                              ▼
                      ┌──────────────┐
                      │  checkpoint  │     training/checkpoint.py
                      └──────────────┘     flush dirty pages + atomic meta.json
```

**That throughput number explains almost every design decision below.** Anything
on this path that allocates an object, looks up an attribute, or calls an
unnecessary function costs real training progress.

---

## Module map

```
engine/       bitboard core + a small stateful Game wrapper
agents/       random, heuristic, expectimax, learned + a name→agent registry
training/     n-tuple network, TD learner, rewards, stats, checkpoints, trainer
evaluation/   the fixed, seeded evaluation procedure and its statistics
experiments/  runs a config, evaluates it, stores config+result together
dashboard/    stdlib HTTP server, JSON API, static front end, live game thread
config/       default.json plus 18 experiment configs
tests/        142 tests: unit, integration, end-to-end, plus a benchmark
```

Four command-line entry points sit on top: `train.py`, `evaluate.py`,
`experiment.py`, `server.py`.

| Module | Responsibility |
|---|---|
| [`engine/board.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/engine/board.py) | Bitboard primitives: move tables, spawn, queries. No I/O, no classes. |
| [`engine/game.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/engine/game.py) | Small stateful wrapper for code that is *not* the hot loop |
| [`agents/heuristic.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/agents/heuristic.py) | Precomputed static evaluator + one-ply agent |
| [`agents/expectimax.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/agents/expectimax.py) | Max/chance search with probability cutoff |
| [`training/ntuple.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/training/ntuple.py) | Tuples, symmetries, index tables, mmap, code generation |
| [`training/learner.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/training/learner.py) | TD(0) afterstate learning — the innermost loop |
| [`training/trainer.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/training/trainer.py) | The loop, reporting, checkpoint scheduling, workers |
| [`evaluation/evaluator.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/evaluation/evaluator.py) | Fixed seeded evaluation and its statistics |
| [`dashboard/server.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/dashboard/server.py) | HTTP server and JSON API |

---

## The bitboard

A 2048 board is 16 cells, each holding a power of two or nothing. Storing the
**exponent** instead of the value means each cell fits in 4 bits:

```
0 → empty    1 → 2     2 → 4     3 → 8    ...   11 → 2048
12 → 4096    13 → 8192   14 → 16384   15 → 32768
```

Sixteen cells × 4 bits = **64 bits**, so an entire board is a single Python
`int`.

```
 cell indices          bit layout
 0  1  2  3            row 0 = bits  0..15
 4  5  6  7            row 1 = bits 16..31
 8  9 10 11            row 2 = bits 32..47
12 13 14 15            row 3 = bits 48..63
```

Why it matters:

- **No allocation.** Copying a board copies an integer. A 4×4 list of lists
  would allocate five objects per move and dominate the profile.
- **Whole rows are array indices.** A row is 16 contiguous bits — a number from
  0 to 65,535 — usable *directly* as a table index. This is what makes the next
  section possible.
- **Cheap queries.** "Is the game over?", "how many empty cells?", "what is the
  largest tile?" all become a few shifts and lookups.

---

## Precomputed row tables

Because a row is a 16-bit number, every possible row — all 65,536 of them — is
precomputed once at import. After that, merge rules are never evaluated again.

A horizontal move becomes four lookups and three ORs:

```python
nb = _L0[r0] | _L1[r1] | _L2[r2] | _L3[r3]
sc = _SCORE_LEFT[r0] + _SCORE_LEFT[r1] + _SCORE_LEFT[r2] + _SCORE_LEFT[r3]
```

Vertical moves need the board transposed so columns become rows. The obvious
implementation transposes, slides and transposes back. This project's `_U`/`_D`
tables **fold the un-transpose into the table itself**, so a vertical move costs
one transpose instead of two — measured at **3.62 µs → 2.29 µs** for about 4 MB
of tables. That is the trade made repeatedly here: memory is cheap, interpreted
Python is not.

Three properties come free:

1. **One source of truth for the rules.** The slide function is written in the
   most obvious way possible, runs 65,536 times at import, and never again. The
   subtle rule — a tile formed by a merge cannot merge again in the same move —
   exists in exactly one place.
2. **Exhaustive testability.** The test suite verifies **all 65,536 rows**
   against an independently written reference. There is no "most rows probably
   work".
3. **Speed without C.** About **141,000 moves/second** in pure CPython on a
   1.8 GHz Celeron.

The same idea appears twice more: the heuristic evaluator precomputes every
line-local feature into a 65,536-entry table, and the n-tuple network
precomputes row→index tables.

---

## The n-tuple network

`V(board)` is a sum of lookups over small cell patterns. The conceptual side is
covered in [How the Learned AI Works](How-the-Learned-AI-Works#idea-4-the-n-tuple-network);
what makes it *fast* is three implementation choices:

**Row-partial index tables.** Building a lookup index the obvious way costs a
shift-and-mask per cell. Instead, for each (tuple, symmetry) variant there is a
table per board row mapping that row's 16-bit value to the bits of the index it
contributes. An index is then one array read per row the pattern touches, OR'd
together — and the tuple's base offset is folded into the first table so the
generated code needs no addition at all. These tables take a few seconds to
build and are cached in `data/tables/`, so a second process pays ~0.2 s instead
of ~4 s.

**Generated straight-line code.** `value` and `update` are *emitted as Python
source*, fully unrolled over all 32 variants with every table bound as a local,
then compiled with `exec`. An interpreted loop over the variants is far slower.
The generated source is kept on the instance as `.source`, so it stays
inspectable:

```python
from training.ntuple import NTupleNetwork
print(NTupleNetwork("8x4").source[:200])
```

**Memory-mapped float32 storage.** One choice buys three things at once:
several processes share one copy of the weights, a checkpoint only has to flush
dirty pages rather than serialise 268 MB, and a crash leaves almost-current
weights already on disk.

---

## Multiprocessing and worker training

`--workers N` starts N processes that all play games and all update **one
shared weight table**.

```
   parent process                     worker 0            worker 1
   ┌──────────────┐                 ┌──────────┐        ┌──────────┐
   │ aggregates   │◄── results ─────│ plays    │        │ plays    │
   │ stats,       │     (batched)   │ games,   │        │ games,   │
   │ checkpoints, │◄────────────────│ updates  │        │ updates  │
   │ reports      │                 └────┬─────┘        └────┬─────┘
   └──────────────┘                      │                   │
          │                              ▼                   ▼
          └────────────────► checkpoints/<run>/weights.f32 ◄──┘
                              one mmap, shared by all
```

**Weights are never sent between processes.** Every process maps the same file,
and all three supported operating systems guarantee that mappings of one file
are coherent across processes. A weight written in one worker is immediately
visible in the other.

**No locking.** This is the Hogwild! scheme: an update touches ~32 of tens of
millions of weights, so collisions are rare and the occasional lost update is
small noise next to the TD error. Locking would cost far more than it saves.

Only *results* travel over a queue, batched 16 games at a time — per-game IPC
would cost more than a game does. The parent never plays, so it stays
responsive to Ctrl-C and can checkpoint on schedule.

**Start methods.** Linux uses `fork`, so the worker inherits the parent's
already-built tables and open mapping and starts instantly. Windows has no
`fork`, and on macOS forking is unsafe once system frameworks are loaded, so
both use `spawn` — a fresh interpreter handed `(tuple_set, weights_path)` that
maps the file itself. Identical Hogwild semantics; the only cost is a few
seconds of table building per worker at start-up. Because `spawn` re-imports
the main module in the child, every entry point is guarded with
`if __name__ == "__main__":`.

`AI2048_START_METHOD=spawn` forces the other path, and the test suite uses that
to exercise both on every platform. See
[Platform Support](Platform-Support#multiprocessing).

**Determinism.** Each game's spawns come from a deterministic per-game seed, so
with one worker a run is bit-for-bit reproducible. With several, the games are
still seeded but updates interleave, so reruns are statistically rather than
literally identical.

---

## Checkpointing

Two mechanisms, because the two kinds of data have different needs.

**Weights: memory-mapped, flushed.** The kernel is already writing dirty pages
back as training proceeds. A checkpoint calls `flush()`, which moves only pages
that actually changed.

**Metadata: atomic replace.** `meta.json` is small, so it is written to a
temporary file, `fsync`'d, then renamed over the real one. That rename is
atomic on every supported OS, so a reader never sees a half-written file. On
Windows the replace can fail transiently if a reader has the file open, so the
writer retries briefly rather than losing the checkpoint.

`history.jsonl` is append-only and flushed per row: a crash loses at most the
row being written, and the reader tolerates a torn final line rather than
discarding the file.

Ctrl-C is a supported way to stop, not an interruption to be survived: the
handler sets a flag, the loop finishes the current game, and a `finally` block
checkpoints.

Details and file-by-file descriptions:
[Checkpoints and Run Data](Checkpoints-and-Run-Data).

---

## The dashboard

`http.server` from the standard library, no framework, and a front end that
loads nothing from the internet — including the charts, which are drawn on
`<canvas>` directly.

```
browser ──HTTP──► dashboard/server.py ──reads──► data/<run>/status.json
                         │                       data/<run>/history.jsonl
                         │                       data/<run>/evaluations.jsonl
                         │                       checkpoints/<run>/meta.json
                         │
                         └──► dashboard/live.py ──► weights.f32 (READ-ONLY)
                                    plays its own game in a thread
```

**The dashboard never talks to the trainer.** It reads files, and for live games
it opens the weights through a read-only mapping, so nothing it does can
disturb a run in progress.

The live game runs in a background thread that stays only ~48 frames ahead of
what the browser has consumed. That buffer *is* the throttle: at 1× playback it
computes about eight moves a second and leaves the rest of the CPU to training.

Liveness detection: the trainer heartbeats `status.json` every three seconds; a
status older than fifteen seconds, or one whose PID no longer exists, is
reported as stopped rather than as phantom training. The PID check is a
read-only handle probe on Windows, because the POSIX `os.kill(pid, 0)` idiom
would *terminate* the trainer there.

---

## Dependency direction

Strictly one way:

```
                    entry points  (train / evaluate / experiment / server)
                          │
        ┌─────────────────┼──────────────────┬──────────────┐
        ▼                 ▼                  ▼              ▼
   dashboard/        experiments/        evaluation/     training/
        │                 │                  │              │
        └─────────────────┴──────────────────┴──────────────┤
                                                            ▼
                                                        agents/
                                                            │
                                                            ▼
                                                        engine/
```

**Nothing in `engine/` imports anything from the project.** It is pure board
mechanics with no I/O, no rendering and no knowledge that agents exist — which
is what makes it exhaustively testable and reusable.

---

## Design principles

If you are extending this project, these are the rules the existing code
follows:

1. **The hot loop pays for nothing it does not use.** No objects, no attribute
   lookups, no abstraction on the per-move path.
2. **Trade memory for interpreted work.** Precompute anything that fits in a
   table.
3. **Measure, then keep.** Every optimisation in the comments carries its
   before/after number, and each was verified to produce bit-identical results
   first.
4. **Separate what changes from what measures it.** Training statistics and
   fixed-seed evaluation are deliberately different subsystems.
5. **Standard library only.** See [Contributing](Contributing#the-ground-rules).

---

## Related

- [How the Learned AI Works](How-the-Learned-AI-Works) — the algorithm
- [Checkpoints and Run Data](Checkpoints-and-Run-Data) — the on-disk format
- [Platform Support](Platform-Support) — what differs between operating systems
- [`docs/ARCHITECTURE.md`](https://github.com/esturisky7-ux/2048-ai/blob/main/docs/ARCHITECTURE.md) — the long-form reference
