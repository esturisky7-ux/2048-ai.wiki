# Checkpoints and Run Data

Everything this project writes to disk: what each file is, how resuming works,
what is safe to delete, and why none of it is in Git.

- [What a run is](#what-a-run-is)
- [The file layout](#the-file-layout)
- [`checkpoints/<run>/`](#checkpointsrun)
- [`data/<run>/`](#datarun)
- [`data/tables/` and `data/experiments/`](#datatables-and-dataexperiments)
- [Crash safety](#crash-safety)
- [How resuming works](#how-resuming-works)
- [Snapshots](#snapshots)
- [Disk usage and cleanup](#disk-usage-and-cleanup)
- [Why none of this is in Git](#why-none-of-this-is-in-git)
- [Sharing a trained agent](#sharing-a-trained-agent)

---

## What a run is

A **run** is one training experiment: its own weights, its own statistics, its
own history. Runs are completely independent, and you can have as many as disk
allows.

```bash
python3 train.py --games 20000 --run bigrun
python3 train.py --list-runs
```

```
run                            games   best score  best tile  tuple set
default                       66,000      172,236      8,192  4x6
```

The run name appears in two directories and in every command that touches it
(`--run NAME`), and the dashboard's selector switches between them.

---

## The file layout

Everything the project writes lives inside the project directory. Nothing goes
to your home directory, a system path or a cache directory.

```
2048-ai/
├── checkpoints/
│   └── <run>/
│       ├── weights.f32      the agent itself — memory-mapped float32
│       ├── meta.json        games played, records, alpha, last evaluation
│       ├── config.json      the resolved config this run was created with
│       └── snapshots/       optional frozen weight copies
└── data/
    ├── <run>/
    │   ├── history.jsonl    one row per report interval — the charts
    │   ├── evaluations.jsonl  every fixed evaluation ever run
    │   └── status.json      heartbeat the dashboard polls
    ├── tables/              rebuildable lookup-table caches
    └── experiments/         experiment results, config included
```

All of it is created automatically on first use. Neither directory is in Git.

---

## `checkpoints/<run>/`

### `weights.f32` — the agent

A flat array of `float32` values, memory-mapped. Its length is determined
entirely by the network shape:

| Tuple set | Weights | File size |
|---|---|---|
| `4x6` *(default)* | 67,108,864 | 268 MB |
| `4x5` | 4,194,304 | 17 MB |
| `8x4` | 524,288 | 2 MB |

There is no header and no metadata inside the file — the shape is recorded in
`meta.json`. That is why the file alone is not enough to load an agent; you also
need to know its tuple set.

On Linux and macOS the file is created **sparse**, so it only occupies the pages
actually written. A `4x6` run that has played a few thousand games typically
uses well under 100 MB of real disk even though it reports 268 MB apparent
size. On Windows (NTFS) it occupies its full size immediately.

### `meta.json` — the run's state

Small, human-readable, and rewritten atomically at every checkpoint:

| Field | Contents |
|---|---|
| `games` | Lifetime game count — what `--resume` continues from |
| `tuple_set` | Network shape, checked on resume |
| `all_time` | Totals and records: games, moves, score sum, best score and the game it happened on, best tile, longest game, cumulative training seconds, per-milestone counts |
| `rolling` | Summary of the last `rolling_window` games at save time |
| `alpha` | Learning rate in effect |
| `seed` | Tile-spawn seed |
| `last_eval` | The most recent fixed evaluation: games trained, mean, median, 95% CI, tile rates |
| `saved_at`, `saved_at_iso` | When this checkpoint was written |
| `note` | Why it was written (`final`, `evaluation`, …) |

```bash
python3 -c "import json;print(json.load(open('checkpoints/default/meta.json'))['games'])"
```

### `config.json` — how the run was created

The fully resolved configuration, written when the run is created. This is what
makes a result interpretable later: whatever you were passing on the command
line at the time, the settings that actually applied are recorded here.

---

## `data/<run>/`

### `history.jsonl` — the charts

One JSON object per line, appended every `report_every` games (200 by default).
Each row carries the game count, games/s and moves/s, alpha, the rolling
summary (mean, median, percentiles, max tile, milestone rates) and the all-time
summary.

Append-only and flushed per row, so a crash loses at most the row being
written. The reader tolerates a torn final line rather than discarding the file.

This is the source of the dashboard's performance charts. It is **training
statistics** — a moving target measured while the agent was changing.

### `evaluations.jsonl` — the measured results

One JSON object per fixed-seed evaluation, appended by `evaluate.py` (for
single-agent `learned` evaluations) and by `--eval-every` during training.

Each record has the full report: mean, median, standard deviation, standard
error, the 95% confidence interval, percentiles, move statistics, per-milestone
rates with Wilson intervals, a tile histogram, the seed, and a description of
the agent including how many games it had trained.

These are **evaluation results** — a frozen agent on a fixed game set — and they
are the ones worth quoting. See
[Evaluating Agents](Evaluating-Agents#three-kinds-of-number).

### `status.json` — the heartbeat

A small file the trainer rewrites every ~3 seconds while running, and once more
with `running: false` when it stops. The dashboard polls it to decide whether a
trainer is alive, and combines it with a process-ID liveness check so a stale
file is reported as stopped rather than as phantom training.

It contains a process ID and paths from the machine it ran on, which is one
reason `data/` is not in version control.

---

## `data/tables/` and `data/experiments/`

**`data/tables/`** holds cached n-tuple index tables, one file per network shape
(22–34 MB each). Building them takes a few seconds; caching means the second
process to touch a network — a worker, the evaluator, the dashboard — pays
about 0.2 s instead of about 4 s. They are pure derived data: deleting them
costs one rebuild.

**`data/experiments/`** holds one JSON file per experiment run, each containing
the result *and* the full resolved config that produced it. See
[Experiments and Configuration](Experiments-and-Configuration).

---

## Crash safety

Two different mechanisms, because the two kinds of data have different needs.

**Weights: memory-mapped and flushed.** The operating system is already writing
dirty pages back as training proceeds. A checkpoint calls `flush()`, which moves
only the pages that actually changed — nothing has to serialise 268 MB. After a
hard power loss the file on disk is almost current.

**Metadata: atomic replace.** `meta.json` is written to a temporary file,
`fsync`'d, then renamed over the real one. That rename is atomic on Linux,
macOS and Windows, so a reader never observes a half-written file. On Windows
the replace can fail transiently if another process has the file open — which
the dashboard briefly does on every poll — so the writer retries briefly rather
than failing.

**In practice:**

| Event | What you lose |
|---|---|
| Ctrl-C | Nothing. The current game finishes and a checkpoint is written. |
| Ctrl-C twice | Games since the last automatic checkpoint (2,000 by default). |
| Process killed | Same as above. |
| Power cut | Same as above; the weight file is near-current, metadata is intact. |

Tighten the window with `--checkpoint-every 500` if you like; the cost is a
`flush()` and a small JSON write.

---

## How resuming works

```bash
python3 train.py --resume
python3 train.py --resume --run bigrun --games 20000
```

On resume the trainer:

1. reads `meta.json` for the game count and all-time statistics;
2. reads `config.json` and layers it over the defaults, then applies any
   command-line overrides;
3. **verifies the tuple set matches**, and refuses to continue if it does not —
   a mismatched shape would reinterpret the weight file as noise;
4. memory-maps `weights.f32` and continues.

The game counter, records, learning-rate schedule and tile statistics all carry
over, so the progress line picks up exactly where it stopped. `--games` on a
resume always means *this session's* games, never a lifetime target.

If there is no checkpoint, the command fails cleanly and tells you how to create
one rather than silently starting from scratch.

---

## Snapshots

```bash
python3 train.py --games 100000 --snapshot-every 25000
```

writes frozen copies as training passes each interval:

```
checkpoints/default/snapshots/games-000025000.f32
checkpoints/default/snapshots/games-000050000.f32
```

Evaluate one directly:

```bash
python3 evaluate.py --agent learned --games 200 \
    --checkpoint checkpoints/default/snapshots/games-000025000.f32
```

Because evaluation replays a fixed set of seeded games, comparing snapshots is
the cleanest possible demonstration that training works: everything except the
weights is held constant.

Each snapshot is a **full copy** of the weight file — 268 MB apiece with the
default network — so choose a generous interval.

---

## Disk usage and cleanup

Check what a run is using:

```bash
du -sh checkpoints/* data/*
```

```powershell
Get-ChildItem checkpoints, data | ForEach-Object { "{0}  {1:N0} MB" -f $_.Name, ((Get-ChildItem $_.FullName -Recurse -File | Measure-Object Length -Sum).Sum / 1MB) }
```

| Safe to delete | Consequence |
|---|---|
| `data/tables/` | Rebuilt automatically, a few seconds |
| `checkpoints/*/snapshots/` | Loses the frozen copies only; the live agent is untouched |
| `data/<run>/history.jsonl` | Loses the dashboard charts for that run; training is unaffected |
| `data/<run>/status.json` | Regenerated on the next training run |

**Not safe to delete if you want to keep the agent:** `checkpoints/<run>/weights.f32`
and `meta.json`.

Start a run over completely:

```bash
rm -rf checkpoints/default data/default
```

```powershell
Remove-Item -Recurse -Force checkpoints\default, data\default
```

Or simply train under a new `--run` name and leave the old one alone.

---

## Why none of this is in Git

`.gitignore` excludes `checkpoints/`, `data/`, `*.f32`, `*.jsonl` and `*.bin`,
for four separate reasons:

1. **Size.** The default weight file is 268 MB — well past GitHub's 100 MB
   per-file limit — and the index caches are 22–34 MB each.
2. **It is derived data.** Weights are the output of training; index tables are
   the output of a computation. Neither is source.
3. **It is machine-specific.** `status.json` records a process ID, and
   evaluation records contain absolute paths from the machine that produced
   them.
4. **Churn.** A binary file rewritten continuously would make the repository
   history enormous and useless.

The repository is fully usable without any checkpoint — you train your own,
which is the point. [Quick Start](Quick-Start) gets you a working agent in
about a minute.

---

## Sharing a trained agent

Do **not** commit a `.f32` file. To share one:

1. Attach it to a **GitHub Release** (Releases allow files up to 2 GB).
2. Record the tuple set it was trained with — the file alone does not say.
   `meta.json` has it, so attaching that too is helpful.
3. The recipient runs:

```bash
python3 evaluate.py --agent learned --checkpoint path/to/downloaded.f32
```

To drop it into a run instead, place it at `checkpoints/<run>/weights.f32`
alongside a `meta.json` recording the matching `tuple_set`, or simply pass
`--checkpoint` wherever a learned agent is used — including the dashboard, via
the run selector.

Consider the smaller networks for sharing: `4x5` is 17 MB and `8x4` is 2 MB,
both of which are far more convenient to distribute than 268 MB.

---

## Related

- [Training Guide](Training-Guide#resuming) — resuming and stopping
- [Architecture](Architecture#checkpointing) — why it is built this way
- [Evaluating Agents](Evaluating-Agents) — what the evaluation records mean
- [Troubleshooting](Troubleshooting#disk-and-files) — when something is wrong on disk
