# Troubleshooting

Symptoms, causes and fixes. If your problem is not here, run

```bash
python3 train.py --check
```

and include its five lines of output when you
[open an issue](https://github.com/esturisky7-ux/2048-ai/issues) — it reports
the project version, the Python version, the platform and the multiprocessing
start method.

- [Python and installation](#python-and-installation)
- [Training](#training)
- [Evaluation](#evaluation)
- [The dashboard](#the-dashboard)
- [Disk and files](#disk-and-files)
- [Platform-specific](#platform-specific)
- [Still stuck](#still-stuck)

---

## Python and installation

### `python3: command not found` on Windows

Use **`py`** (or `python`). `python3` is a Unix convention and generally does
not work on Windows.

```powershell
py train.py --check
```

If none of the three work, Python is not on `PATH`. Reinstall it from
<https://www.python.org/downloads/windows/> with **“Add python.exe to PATH”**
ticked.

### Typing `python` opens the Microsoft Store

That is Windows' placeholder for a missing Python. Install the real one from
<https://www.python.org/downloads/windows/> and use `py`.

### `SyntaxError` on start-up

You are on a Python older than 3.10. Check with:

```bash
python3 --version
```

3.10 is the minimum. See [Installation](Installation).

### `python3 -m venv` fails with an `ensurepip` error

On Debian/Ubuntu the venv module is packaged separately. You do not need a
virtual environment at all here — but if you want one:

```bash
sudo apt install python3-venv          # or:
python3 -m venv --without-pip .venv    # this project needs no pip
```

### `ModuleNotFoundError` for a project module

You are running the script from outside the project directory in a way that
loses the project root. Run the entry points from the repository root:

```bash
cd /path/to/2048-ai
python3 train.py --check
```

---

## Training

### `no checkpoint for run 'default'`

Nothing has been trained yet under that name. Create it:

```bash
python3 train.py --games 1000
```

or point at a run that does exist with `--run NAME`. List what you have:

```bash
python3 train.py --list-runs
```

### `checkpoint was trained with tuple set 'X' but config says 'Y'`

You are trying to resume a run with a different network shape. The weight file's
length is fixed by the shape, so continuing would reinterpret it as noise —
which is why it refuses instead.

Either drop the `--tuple-set` flag and resume normally, or start a **new** run:

```bash
python3 train.py --games 20000 --run second-try --tuple-set 4x5
```

### Training is slower than the published numbers

Usually expected. As the agent improves, games get much longer — a game reaching
4096 lasts several thousand moves instead of a few hundred — so **games/s falls
while moves/s stays roughly flat**. Watch moves/s.

If moves/s is also low:

- check nothing else is using the CPU;
- try `--workers N` up to your core count;
- remember the published figures come from one specific laptop — see
  [Performance and Benchmarks](Performance-and-Benchmarks#the-reference-machine).

### Training seems stuck at a low score

Give it more games. A few thousand games is very early. On the recorded run the
rolling 2048 rate crossed 50% at about 13,500 games, and the agent was still
improving at 66,000. See
[Training Guide](Training-Guide#how-long-until-it-is-good).

Also check you have not left a shaping reward on that changes the objective —
`checkpoints/<run>/config.json` records exactly what the run is using.

### `--workers 4` is slower than `--workers 2`

You are oversubscribing the CPU. Use at most one worker per core; `train.py`
prints a warning when you ask for more than the machine has.

### Two workers give different results each run

Expected. With one worker a run is bit-for-bit reproducible from its seed; with
several, the games are still seeded but weight updates interleave between
processes, so reruns are statistically rather than literally identical. This is
inherent to the lock-free scheme —
[Architecture](Architecture#multiprocessing-and-worker-training).

### Workers take several seconds to start on Windows or macOS

Expected. Those platforms use `spawn`, so each worker builds its lookup tables
once at start-up. It is a one-time cost per session, and single-worker training
is unaffected. See [Platform Support](Platform-Support#multiprocessing).

### I interrupted training — did I lose it?

No. Ctrl-C finishes the current game, writes a checkpoint and exits:

```
stopping after the current game; checkpointing (Ctrl-C again to force quit)
```

A *second* Ctrl-C exits immediately, losing only the games since the last
automatic checkpoint (2,000 by default). Resume with:

```bash
python3 train.py --resume
```

---

## Evaluation

### `no trained weights at ... (run 'default' has not been trained yet)`

Nothing has been trained, or you are pointing at the wrong run:

```bash
python3 train.py --games 1000          # train something
python3 evaluate.py --games 50 --run bigrun    # or pick the right run
```

`random` and `heuristic` need no weights and can be evaluated immediately.

### Evaluation is very slow

Agent speeds differ by more than 500×. On the reference machine:

| Agent | Roughly |
|---|---|
| `random` | 700+ games/s |
| `heuristic` | ~98 games/s |
| `learned` | ~5 games/s |
| `expectimax` | ~1.4 games/s |

Lower `--games` for expectimax — 50 is a sensible budget. A strong learned agent
is slow simply because its games are long.

### Two evaluations of the same agent give different numbers

Check the seed. The evaluation seed is fixed (987654 by default) precisely so
this does not happen; if you passed a different `--seed`, you evaluated a
different set of games.

If the seed is the same and the numbers still differ, you are comparing
different *agents* — for example a checkpoint that trained further in between,
or a different `--depth`. The report's header line states the agent, its depth
and how many games it had trained.

### The confidence intervals overlap — which agent is better?

Neither has been shown to be better. Either raise `--games` until they separate,
or report the overlap. See
[Evaluating Agents](Evaluating-Agents#the-statistics).

---

## The dashboard

### `Address already in use` / it will not start

Something else has port 8000:

```bash
python3 server.py --port 8080
```

The error message suggests exactly this.

### “No training process running” while training is running

Almost always the **run selector** pointing at a different run. It is in the top
right, and the URL carries `?run=NAME`.

Otherwise, the dashboard decides from a heartbeat file the trainer rewrites
every ~3 seconds plus a check that the process ID still exists. A status older
than 15 seconds is treated as stale. If the trainer's terminal is showing
progress and the dashboard still disagrees, check they are looking at the same
project directory.

### The charts are empty

No history yet. Rows are written every `--report-every` games (200 by default),
so train a few hundred games and reload.

### “Watch game” reports there are no weights

That run has not been trained. Train it, switch runs, or watch `heuristic` or
`random`, which need no weights.

### The live game is very slow

Check the **Speed** selector — at 0.25× it is slow on purpose. Expectimax at
depth 3 is also genuinely slow: a few moves per second is normal.

The viewer is deliberately throttled so it cannot steal CPU from training; it
stays only a few dozen moves ahead of what your browser has consumed.

### Can I reach the dashboard from another machine?

Only if you deliberately change `--host`, and you should read
[Security and Networking](Security-and-Networking) before you do. There is no
authentication of any kind.

---

## Disk and files

### Disk filled up

| Safe to delete | Consequence |
|---|---|
| `data/tables/` | Rebuilt automatically in a few seconds |
| `checkpoints/*/snapshots/` | Loses frozen copies only (268 MB each with `4x6`) |
| `data/<run>/history.jsonl` | Loses that run's dashboard charts |

```bash
rm -rf data/tables checkpoints/*/snapshots
```

```powershell
Remove-Item -Recurse -Force data\tables
```

### The weight file is 268 MB and I do not have the space

Use a smaller network when creating a run:

```bash
python3 train.py --games 20000 --run small --tuple-set 4x5   # 17 MB
python3 train.py --games 20000 --run tiny  --tuple-set 8x4   # 2 MB
```

On Linux and macOS the `4x6` file is sparse and only occupies what has been
written; on Windows it takes its full size immediately. See
[Installation](Installation#disk-space-and-network-size).

### I want to start completely over

```bash
rm -rf checkpoints/default data/default
```

```powershell
Remove-Item -Recurse -Force checkpoints\default, data\default
```

Or just train under a new `--run` name and leave the old one alone.

### A checkpoint seems corrupt after a crash

Unlikely by design — metadata is written atomically and weights are flushed
pages of a memory map. Try:

```bash
python3 train.py --list-runs          # does it still read?
python3 train.py --resume --games 10  # does it continue?
```

If `meta.json` is unreadable, the run's history is lost but the weight file may
still be usable via `--checkpoint`, provided you know its tuple set. See
[Checkpoints and Run Data](Checkpoints-and-Run-Data#crash-safety).

---

## Platform-specific

### Windows: a training run crashed when it finished

If you are on an old checkout, this may be the `os.path.relpath` bug that
crashed when the project and the working directory were on different drive
letters. Update:

```powershell
git pull
```

### Windows: Ctrl-C does not seem to stop training

It should — it saves and exits. If the window is unresponsive, Ctrl-Break is
handled identically. A second interrupt exits immediately.

### macOS: `python3` opens a developer-tools prompt

That is the macOS stub. Install a real Python from
<https://www.python.org/downloads/macos/> or with `brew install python`.

### Linux: `python3 -m unittest discover -s tests` fails to import

Run it from the repository root, and use `-s tests` exactly — the `tests`
directory is not a package, so `-t .` will fail with
`Start directory is not importable`.

---

## Still stuck

1. Run `python3 train.py --check` (Windows: `py train.py --check`).
2. Note the exact command you ran and the full error, including the traceback.
3. If it involves training results, include `checkpoints/<run>/config.json` and
   the game count — behaviour depends on both.
4. [Open an issue](https://github.com/esturisky7-ux/2048-ai/issues).

Reports from Windows and macOS are especially welcome, since those platforms
are verified by CI rather than by hand. See
[Contributing](Contributing#reporting-a-bug).

---

## Related

- [Installation](Installation) · [Quick Start](Quick-Start)
- [Platform Support](Platform-Support) — what differs per OS
- [Checkpoints and Run Data](Checkpoints-and-Run-Data) — what is on disk
- [Command Reference](Command-Reference) — every flag
