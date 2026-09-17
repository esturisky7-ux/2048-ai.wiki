# Platform Support

The project runs on **Linux, macOS and Windows**, with Python 3.10 or newer and
no external dependencies on any of them.

- [Status](#status)
- [What CI actually runs](#what-ci-actually-runs)
- [What was made portable](#what-was-made-portable)
- [Multiprocessing](#multiprocessing)
- [Documented differences](#documented-differences)
- [Command differences](#command-differences)
- [Python version support](#python-version-support)
- [If you hit a platform problem](#if-you-hit-a-platform-problem)

---

## Status

| Platform | Status |
|---|---|
| **Linux** | Developed and hand-tested here: the complete test suite, long real training runs, and a from-scratch clone-and-run. Also covered by `ubuntu-latest` in CI. |
| **Windows** | Reviewed for Windows specifically, and the **complete test suite passes on `windows-latest`** in CI on every push — including the Ctrl-Break interrupt path and two-worker training. **Not** hand-tested on physical Windows hardware. |
| **macOS** | Same: reviewed, and the **complete test suite passes on `macos-latest`** (Apple silicon) in CI on every push. **Not** hand-tested on physical Apple hardware. |

That distinction is deliberate. "CI green on `windows-latest`" is a strong
signal — it runs the real command-line entry points as subprocesses, interrupts
them, starts the dashboard and streams live games — but it is not the same
claim as "somebody used this on their own Windows laptop for an afternoon".

The `tests` badge on the [Home](Home) page shows the current state of all three;
the [Actions tab](https://github.com/esturisky7-ux/2048-ai/actions) has
per-platform detail.

---

## What CI actually runs

[`.github/workflows/tests.yml`](https://github.com/esturisky7-ux/2048-ai/blob/main/.github/workflows/tests.yml)
runs a 3 × 3 matrix on every push and pull request:

| | Python 3.10 | Python 3.12 | Python 3.13 |
|---|---|---|---|
| **ubuntu-latest** | ✓ | ✓ | ✓ |
| **windows-latest** | ✓ | ✓ | ✓ |
| **macos-latest** | ✓ | ✓ | ✓ |

Each job does four things, and since the project has no dependencies there is
nothing to install first — which makes the workflow a standing check that the
[Installation](Installation) instructions still work:

1. `python train.py --version`
2. `python train.py --check` — the installation self-check
3. `python -m unittest discover -s tests -v` — all 142 tests
4. `python tests/benchmark_engine.py` — the engine benchmark

The end-to-end tests in that suite are what make the platform claim meaningful:
they train, checkpoint, resume, **interrupt training and verify it saved**, run
two workers against one shared checkpoint under *both* process start methods,
evaluate reproducibly, and drive the dashboard including live game streaming.

---

## What was made portable

These are the things that were specifically handled rather than assumed:

**Paths.** Every directory is derived from its own source file's location using
`pathlib`, so nothing depends on the working directory, on `$HOME`, or on `/`
as a separator. There are no hardcoded paths anywhere in the code.

**Printing paths.** `os.path.relpath` raises on Windows when two paths are on
different drive letters — which happens as soon as the project is on `D:` and
the working directory is on `C:`. Progress messages fall back to the absolute
path instead of crashing a training run. (This was a real bug, found by the
Windows CI job.)

**Process liveness.** The dashboard checks whether a trainer is still alive. The
POSIX idiom is `os.kill(pid, 0)` — but on Windows `os.kill` calls
`TerminateProcess` for any signal other than the two console events, so that
idiom would *kill the training process it was asking about*. Windows gets a
read-only handle probe via `ctypes` instead.

**Interrupts.** Ctrl-C saves and exits cleanly everywhere. Windows also delivers
Ctrl-Break as `SIGBREAK`, whose default action terminates the process, so it is
handled identically to Ctrl-C. `SIGTERM` is registered only where it exists.

**Text files.** Every JSON and JSONL file is read and written as UTF-8
explicitly, rather than inheriting a locale-dependent default encoding.

**Atomic writes.** `os.replace` is atomic on all three platforms, but Windows
refuses to replace a file another process has open — which the dashboard briefly
does on every poll. The checkpoint writer retries briefly instead of failing.

**Static file serving.** URL paths are split as POSIX and rejoined with
`pathlib`, then resolved and checked to be inside the static directory, so
traversal attempts are rejected on every platform regardless of separator.

Several of these are directly covered by the `TestPortability` tests in
[`tests/test_infra.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/tests/test_infra.py),
which run on all three platforms.

---

## Multiprocessing

This is the one place where the platforms genuinely differ.

| Platform | Start method | Why |
|---|---|---|
| **Linux** | `fork` | The worker inherits the parent's already-built lookup tables and open weight mapping, so it starts instantly and costs no extra memory |
| **macOS** | `spawn` | Forking is unsafe on macOS once system frameworks are loaded; CPython has defaulted away from it since 3.8 |
| **Windows** | `spawn` | Windows has no `fork` at all |

Under `spawn` the worker is handed `(tuple_set, weights_path)` and maps the
weight file itself. **The Hogwild semantics are identical**, because all three
operating systems guarantee that mappings of the same file are coherent between
processes — the weights really are shared either way.

The only visible difference is start-up: each spawned worker spends a few
seconds building its lookup tables. That is a one-time cost per session, and
single-worker training is identical everywhere.

```
  starting 2 worker(s) with 'spawn'; each builds its lookup tables once (a few seconds)
```

Check which method your platform will use:

```bash
python3 train.py --check
```

Force the other one, which is how the test suite exercises both paths on every
platform:

```bash
AI2048_START_METHOD=spawn python3 train.py --resume --games 200 --workers 2
```

```powershell
$env:AI2048_START_METHOD = "spawn"
py train.py --resume --games 200 --workers 2
Remove-Item Env:\AI2048_START_METHOD
```

Because `spawn` re-imports the main module in the child, every entry point is
guarded with `if __name__ == "__main__":`. Keep that in mind if you add one —
see [Contributing](Contributing#the-ground-rules).

---

## Documented differences

Things that genuinely are not identical, stated rather than papered over:

| Difference | Platforms | Impact |
|---|---|---|
| Worker start-up cost | macOS, Windows | A few seconds per worker per session under `spawn`. None with one worker. |
| Sparse weight files | Linux, macOS only | The 268 MB `4x6` file occupies only what is written on Linux/macOS; on Windows (NTFS) it occupies its full size immediately |
| Dashboard priority | POSIX only | The server lowers its own scheduling priority with `os.nice`; there is no equivalent call on Windows, so it simply does not |
| Multi-worker reproducibility | all | Single-worker runs are bit-for-bit reproducible; multi-worker runs are statistically identical only — inherent to Hogwild, not a platform issue |

---

## Command differences

Only the interpreter name changes:

| | Linux | macOS | Windows |
|---|---|---|---|
| Run a script | `python3 train.py` | `python3 train.py` | `py train.py` |
| Run tests | `python3 -m unittest discover -s tests` | same | `py -m unittest discover -s tests` |
| Set an env var | `VAR=value python3 …` | same | `$env:VAR = "value"` |
| Delete a directory | `rm -rf checkpoints/default` | same | `Remove-Item -Recurse -Force checkpoints\default` |

`py` is the launcher installed by python.org on Windows and is the most reliable
way to start Python there. `python` usually works too; `python3` generally does
**not** and may open the Microsoft Store.

Every flag, file layout and behaviour is otherwise identical. The
[Command Reference](Command-Reference) gives Windows equivalents throughout.

---

## Python version support

**Python 3.10 or newer.** CI covers 3.10, 3.12 and 3.13 on all three platforms.

3.10 is the floor. `python3 train.py --check` reports the Python it is running
on and stops with an explicit "Python 3.10 or newer is required" error below
that. On an old enough Python you may instead get a `SyntaxError` before any of
the project's own code runs — either way, check your version first:

```bash
python3 --version
```

There is no upper bound in the code. If a future Python breaks something, CI
will say so before you do.

---

## If you hit a platform problem

1. Run `python3 train.py --check` (or `py train.py --check`) and keep the
   output — it reports version, Python, platform and start method in five lines.
2. Check [Troubleshooting](Troubleshooting) for the symptom.
3. Open an issue with that output and the exact command you ran. Windows and
   macOS reports are especially welcome, since those platforms are CI-verified
   rather than hand-tested.

---

## Related

- [Installation](Installation) — per-platform setup
- [Troubleshooting](Troubleshooting) — platform-specific symptoms
- [Architecture](Architecture#multiprocessing-and-worker-training) — how workers share weights
- [Contributing](Contributing) — keeping changes portable
