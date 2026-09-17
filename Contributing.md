# Contributing

Bug reports, questions and pull requests are all welcome.

> The authoritative version of these rules lives in
> [`CONTRIBUTING.md`](https://github.com/esturisky7-ux/2048-ai/blob/main/CONTRIBUTING.md)
> in the repository. This page adds context and links into the rest of the wiki.

- [Before you start](#before-you-start)
- [Reporting a bug](#reporting-a-bug)
- [The ground rules](#the-ground-rules)
- [Running the tests](#running-the-tests)
- [Writing tests](#writing-tests)
- [Code style](#code-style)
- [Good first contributions](#good-first-contributions)
- [Pull requests](#pull-requests)
- [License](#license)

---

## Before you start

Run this and keep the output — it identifies the version, Python, platform and
multiprocessing mode in five lines:

```bash
python3 train.py --check
```

```powershell
py train.py --check
```

---

## Reporting a bug

A useful report says:

1. **what you ran** — the full command line;
2. **what happened** — including the traceback if there is one;
3. **what you expected** instead;
4. the output of `python3 train.py --check`.

If it involves training results, include the run's
`checkpoints/<run>/config.json` and its game count, because behaviour depends on
both. See [Checkpoints and Run Data](Checkpoints-and-Run-Data).

**Windows and macOS reports are especially valuable.** Those platforms are
verified by CI rather than by hand, so a report from someone actually using one
is worth a great deal. See [Platform Support](Platform-Support#status).

[Open an issue →](https://github.com/esturisky7-ux/2048-ai/issues)

---

## The ground rules

### Zero dependencies

The project uses only the Python 3 standard library, and that is a feature
rather than an accident: anyone can clone it and run it with no install step, on
any machine, offline. A pull request that adds a dependency needs a strong case
for why the standard library genuinely cannot do the job.

This is also why there is no NumPy: for single 64-bit-integer boards it is
*slower* than plain Python ints, because it pays array-object overhead per
operation with no vectorisation to win it back.

### Performance claims need measurements

The engine and the training loop were optimised by profiling, and the comments
record the before/after numbers (for example `3.62 µs → 2.29 µs`). If you change
something on the hot path, include the measurement —
`python3 tests/benchmark_engine.py` is the standard one — and say what machine
it came from. See
[Performance and Benchmarks](Performance-and-Benchmarks#engine-throughput).

### Correctness before speed

Several optimisations here exist because they were verified to produce
**bit-identical** results first. Keep that order.

### Do not break checkpoint compatibility silently

The weight file is a flat `float32` array whose length is determined by the
tuple set, with no header. Changing a tuple definition therefore makes every
existing checkpoint meaningless while still loading successfully. If a change
would do that, say so prominently in the pull request.

### Cross-platform

The project runs on Linux, Windows and macOS, and CI tests all three on every
push. Things to watch for:

- Build paths from the source file's location with `pathlib`; never hardcode a
  separator, a home directory or a working directory.
- Open text files with `encoding="utf-8"` explicitly.
- `os.path.relpath` raises across Windows drive letters — use the project's
  `display_path` helper for anything you print.
- Do not assume `fork`. Anything touching multiprocessing must work under
  `spawn` too: arguments must be picklable, and entry points must be guarded
  with `if __name__ == "__main__":`.
- `os.kill(pid, 0)` is **not** a liveness probe on Windows — it terminates the
  process.
- Do not assume a shell, a POSIX signal, or any command-line tool exists.

The `TestPortability` class in `tests/test_infra.py` covers several of these.
More context: [Platform Support](Platform-Support#what-was-made-portable).

---

## Running the tests

```bash
python3 -m unittest discover -s tests          # everything, ~70 s
python3 -m unittest tests.test_engine          # one module
python3 tests/benchmark_engine.py              # throughput benchmark
```

```powershell
py -m unittest discover -s tests
```

**All 142 must pass** before a pull request is ready. The end-to-end module
drives the real command-line entry points as subprocesses, so it is slower than
the rest and worth running last.

To exercise the multiprocessing path the other platforms use:

```bash
AI2048_START_METHOD=spawn python3 -m unittest tests.test_end_to_end
```

### What the suite covers

| Module | Tests | Covers |
|---|---|---|
| `test_engine.py` | 37 | Merge rules including `2 2 2 2 → 4 4 . .` and `4 4 8 8 → 8 16 . .`; that a freshly merged tile cannot merge again in the same move; tile-mass conservation; game-over detection against independent enumeration; spawn distribution. Verifies **all 65,536 possible rows** against a reference written a different way. |
| `test_agents.py` | 21 | Every agent always returns a *legal* move, including on constructed boards with exactly one legal move; the ordering random < heuristic < expectimax genuinely holds; deterministic agents reproduce exactly. |
| `test_learning.py` | 32 | Generated `value`/`update` code matches a naive reference; the symmetry group really is a group; weights survive close and reopen; two memory maps of one file stay in sync; potential-based shaping telescopes to zero; TD updates converge without overshoot; **and that training measurably improves play**. |
| `test_infra.py` | 41 | Atomic writes leave no partial files; corrupt JSON is tolerated; a torn final history line does not lose the rest; percentiles, Wilson intervals and summary statistics are numerically correct; every shipped experiment config is valid; a stale status file is reported as stopped; plus the portability guarantees. |
| `test_end_to_end.py` | 11 | Drives `train.py`, `evaluate.py`, `experiment.py` and `server.py` as real subprocesses: checkpoint, resume from the right game count, **Ctrl-C saves before exiting**, two workers train one shared checkpoint under *both* start methods, evaluation is reproducible, the dashboard serves pages and streams real frames. |

---

## Writing tests

Anything that changes behaviour needs a test. The existing suite is a good model
for what a good test looks like here:

- **Prefer an independent reference over a hardcoded expectation.**
  `test_engine.py` verifies all 65,536 rows against a second implementation
  written a different way, rather than spot-checking a handful of boards.
- **Test the property, not the implementation.** "Training improves play" and
  "TD updates converge without overshoot" are real tests.
- **Test the failure modes too.** Torn files, corrupt JSON, stale status,
  illegal moves on constructed boards, a Windows path that cannot be made
  relative.

---

## Code style

Match the surrounding code:

- standard library only, no formatter enforced, ~79-column lines;
- **module docstrings that explain *why*, not just what** — this codebase leans
  heavily on them, and that is deliberate;
- comments on non-obvious performance tricks, with the measurement;
- no unnecessary abstraction on the hot path.

---

## Good first contributions

If you want to help and are looking for somewhere to start:

- **Use it on real Windows or macOS hardware and report what happens.** Those
  platforms are CI-verified but not hand-tested; a genuine usage report is
  valuable.
- **Run an experiment and report the result.** The 18 shipped configs mostly
  have no recorded results yet — see
  [Experiments and Configuration](Experiments-and-Configuration#the-18-shipped-experiments).
  A well-documented result with adequate `n` is a real contribution.
- **Improve an error message** you found confusing.
- **Add a troubleshooting entry** for something that tripped you up.
- **Profile something.** The hot path has been optimised, but not exhaustively,
  and every improvement here directly buys training throughput.

Please avoid, unless discussed first: adding dependencies, restructuring working
modules for style, or changing tuple definitions (which breaks every existing
checkpoint).

---

## Pull requests

Small and focused beats large and sweeping. Describe what changed and why,
include measurements for anything performance-related, and note explicitly if
behaviour or file formats change.

CI runs the full suite on Ubuntu, Windows and macOS across Python 3.10, 3.12 and
3.13 on every pull request — expect it to catch platform issues you could not
test locally. That is what it is for.

---

## License

By contributing you agree that your contribution is licensed under the
[MIT License](https://github.com/esturisky7-ux/2048-ai/blob/main/LICENSE), the
same as the rest of the project.

---

## Related

- [Architecture](Architecture#design-principles) — the principles the code follows
- [Platform Support](Platform-Support) — what must keep working
- [Experiments and Configuration](Experiments-and-Configuration) — adding an experiment
- [`CONTRIBUTING.md`](https://github.com/esturisky7-ux/2048-ai/blob/main/CONTRIBUTING.md) — the in-repo version
