# Command Reference

Every command, with Windows equivalents where the syntax differs. All flags on
this page are taken from the current `--help` output.

- [Which Python command?](#which-python-command)
- [Getting help](#getting-help)
- [Training](#training)
- [Evaluating](#evaluating)
- [Experiments](#experiments)
- [The dashboard](#the-dashboard)
- [Tests and benchmarks](#tests-and-benchmarks)
- [Environment variables](#environment-variables)
- [Housekeeping](#housekeeping)
- [A typical session](#a-typical-session)

---

## Which Python command?

| Platform | Use | Notes |
|---|---|---|
| Linux | `python3` | `python` often does not exist |
| macOS | `python3` | same |
| Windows | `py` | the launcher installed by python.org; `python` also works, `python3` usually does not |

Everything below is written with `python3`. On Windows, substitute `py`:

```powershell
py train.py --games 1000
```

Nothing else changes — same flags, same output, same file layout.

---

## Getting help

```bash
python3 train.py --help
python3 evaluate.py --help
python3 experiment.py --help
python3 server.py --help
```

Version, Python and platform — the first thing to include in a bug report:

```bash
python3 train.py --version
```

Verify the installation actually works (about two seconds):

```bash
python3 train.py --check
```

---

## Training

`train.py` — see the [Training Guide](Training-Guide) for what the options mean.

### Starting and stopping

```bash
python3 train.py --games 1000                  # a quick first taste
python3 train.py --games 20000                 # a serious run
python3 train.py                               # train until Ctrl-C
python3 train.py --games 20000 --quiet         # no progress lines
```

```powershell
py train.py --games 20000
```

Stop with **Ctrl-C**: training finishes the current game, checkpoints and exits.
Twice quits immediately. Identical on all three platforms.

### Resuming

```bash
python3 train.py --resume                      # continue the 'default' run
python3 train.py --resume --games 20000        # 20k more, then stop
python3 train.py --resume --run bigrun         # continue a named run
```

`--games` always means *this session's* games, never a lifetime total.

### Workers

```bash
python3 train.py --resume --workers 1          # the default
python3 train.py --resume --workers 2
```

Use at most one per CPU core; `train.py` warns if you ask for more.

### Runs and network shape

```bash
python3 train.py --games 20000 --run experiment-a
python3 train.py --games 20000 --tuple-set 4x5     # 17 MB instead of 268 MB
python3 train.py --games 20000 --tuple-set 8x4     # 2 MB, fast, weaker
python3 train.py --list-runs
```

The shape can only be chosen for a **new** run; resuming with a different one is
rejected rather than silently corrupting the weights.

### Learning parameters

```bash
python3 train.py --games 20000 --alpha 0.05            # learning rate
python3 train.py --games 20000 --alpha-decay 0.5       # geometric decay
python3 train.py --games 20000 --epsilon 0.01          # some exploration
python3 train.py --games 20000 --gamma 0.99            # discount
python3 train.py --games 20000 --seed 777              # tile-spawn seed
```

### Reporting, checkpoints, snapshots, evaluation

```bash
python3 train.py --games 20000 --report-every 500
python3 train.py --games 20000 --checkpoint-every 5000
python3 train.py --games 20000 --snapshot-every 10000
python3 train.py --games 20000 --eval-every 5000 --eval-games 200
```

### One-shot actions

```bash
python3 train.py --evaluate-now --eval-games 500   # evaluate the checkpoint and exit
python3 train.py --list-runs                       # runs with a checkpoint
python3 train.py --list-experiments                # configs in config/experiments/
python3 train.py --check                           # verify the install
python3 train.py --version
```

### Config files

```bash
python3 train.py --config baseline --run baseline
python3 train.py --config config/experiments/alpha-low.json
```

### All `train.py` flags

| Flag | Default | Meaning |
|---|---|---|
| `--games N` | `0` | Games this session; 0 = until Ctrl-C |
| `--resume` | off | Continue an existing run from its checkpoint |
| `--run NAME` | `default` | Run name |
| `--config NAME` | — | Config file, or a name from `config/experiments/` |
| `--workers N` | `1` | Training processes |
| `--tuple-set {4x5,4x6,8x4}` | `4x6` | Network shape (new runs only) |
| `--alpha F` | `0.1` | Learning rate |
| `--alpha-decay F` | `1.0` | Geometric decay per `alpha_decay_every` games |
| `--epsilon F` | `0.0` | Random-move probability |
| `--gamma F` | `1.0` | Discount |
| `--seed N` | `12345` | Tile-spawn seed |
| `--checkpoint-every N` | `2000` | Games between checkpoints |
| `--report-every N` | `200` | Games between progress lines |
| `--snapshot-every N` | `0` | Freeze a weight copy every N games; 0 = off |
| `--eval-every N` | `20000` | Fixed evaluation every N games; 0 = off |
| `--eval-games N` | `200` | Games per periodic evaluation |
| `--evaluate-now` | — | Evaluate the current checkpoint and exit |
| `--list-runs` | — | Show runs with a checkpoint, then exit |
| `--list-experiments` | — | Show experiment configs, then exit |
| `--check` | — | Verify the install can train, then exit |
| `--quiet` | off | Suppress periodic progress lines |
| `--version` | — | Version, Python and platform |

---

## Evaluating

`evaluate.py` — see [Evaluating Agents](Evaluating-Agents) for methodology.

### Basics

```bash
python3 evaluate.py --games 200                   # the learned agent
python3 evaluate.py --games 1000                  # tighter intervals
python3 evaluate.py --games 200 --run bigrun
```

### A specific agent

```bash
python3 evaluate.py --agent random     --games 2000
python3 evaluate.py --agent heuristic  --games 1000
python3 evaluate.py --agent expectimax --games 50
python3 evaluate.py --agent learned    --games 200
```

### Comparing on identical games

```bash
python3 evaluate.py --compare random heuristic learned --games 200
python3 evaluate.py --compare random heuristic expectimax learned --games 100
```

Expectimax is slow — 100 games takes over a minute on modest hardware.

### Search settings

```bash
python3 evaluate.py --agent expectimax --depth 3 --prob-cutoff 5e-3 --games 50
python3 evaluate.py --agent expectimax --adaptive --games 50
python3 evaluate.py --agent learned --depth 2 --games 50     # search on learned values
```

### Evaluating a snapshot

```bash
python3 evaluate.py --agent learned \
    --checkpoint checkpoints/default/snapshots/games-000050000.f32
```

```powershell
py evaluate.py --agent learned --checkpoint checkpoints\default\snapshots\games-000050000.f32
```

PowerShell accepts forward slashes too, so the Linux form also works.

### Saving and seeds

```bash
python3 evaluate.py --games 500 --out results.json
python3 evaluate.py --games 500 --no-save        # don't append to the run log
python3 evaluate.py --games 500 --quiet
python3 evaluate.py --games 500 --seed 4242      # a different fixed game set
python3 evaluate.py --games 500 --agent-seed 7   # seed for agents that choose randomly
```

### All `evaluate.py` flags

| Flag | Default | Meaning |
|---|---|---|
| `--games N` | `1000` | Games to play |
| `--agent NAME` | `learned` | `random`, `heuristic`, `expectimax`, `learned` |
| `--compare A B …` | — | Evaluate several agents on identical games |
| `--seed N` | run's config (`987654`) | Evaluation seed |
| `--agent-seed N` | `0` | Seed for agents that make random choices |
| `--run NAME` | `default` | Training run to load |
| `--checkpoint PATH` | — | Explicit `.f32` weight file |
| `--depth N` | `2` | Search depth for expectimax / learned |
| `--prob-cutoff F` | `1e-3` | Expectimax: stop expanding lines rarer than this |
| `--adaptive` | off | Expectimax: search deeper when the board is crowded |
| `--out PATH` | — | Write JSON results here |
| `--no-save` | off | Do not append to the run's `evaluations.jsonl` |
| `--quiet` | off | No progress line |
| `--version` | — | Version, Python and platform |

> The learned agent defaults to depth 1 (the plain trained policy) unless you
> actually pass `--depth`.

---

## Experiments

`experiment.py` — see
[Experiments and Configuration](Experiments-and-Configuration).

```bash
python3 experiment.py --list                            # what is available
python3 experiment.py --run baseline --games 5000
python3 experiment.py --run reward-milestone --games 5000
python3 experiment.py --run search-depth-2              # agent-only, no training
python3 experiment.py --run-all --games 3000            # everything, in turn
python3 experiment.py --compare                         # table of saved results
python3 experiment.py --run baseline --games 5000 --fresh    # discard any prior run
python3 experiment.py --run baseline --games 5000 --workers 2
python3 experiment.py --run baseline --eval-games 400
```

| Flag | Meaning |
|---|---|
| `--list` | Show available experiments |
| `--run NAME` | Run one experiment |
| `--run-all` | Run every experiment in turn |
| `--compare` | Table of saved results |
| `--games N` | Override the config's training games |
| `--eval-games N` | Override the config's evaluation games |
| `--workers N` | Training processes |
| `--fresh` | Delete any existing run for the experiment first |
| `--quiet` | Suppress per-experiment training output |
| `--version` | Version, Python and platform |

Results land in `data/experiments/<name>.json`, each with the full resolved
config that produced it.

---

## The dashboard

`server.py` — see the [Dashboard Guide](Dashboard-Guide).

```bash
python3 server.py                     # http://127.0.0.1:8000/
python3 server.py --open              # and open a browser
python3 server.py --port 8080         # if 8000 is taken
```

```powershell
py server.py --open
```

Stop with Ctrl-C.

| Flag | Default | Meaning |
|---|---|---|
| `--host ADDR` | `127.0.0.1` | Bind address — **do not expose publicly** |
| `--port N` | `8000` | TCP port |
| `--open` | off | Open a browser window |
| `--version` | — | Version, Python and platform |

`--host` on anything other than loopback prints a warning; read
[Security and Networking](Security-and-Networking) first.

### Deep links

```
http://127.0.0.1:8000/?run=bigrun
http://127.0.0.1:8000/?watch=learned&depth=1&speed=5
http://127.0.0.1:8000/?watch=expectimax&depth=3&speed=1
http://127.0.0.1:8000/?watch=learned&seed=1&speed=0
```

| Parameter | Values |
|---|---|
| `run` | any run name from `--list-runs` |
| `watch` | `learned`, `expectimax`, `heuristic`, `random` |
| `depth` | search depth (`learned` and `expectimax`) |
| `speed` | `0.25`, `0.5`, `1`, `2`, `5`, or `0` for maximum |
| `seed` | replays exactly the same game |

---

## Tests and benchmarks

```bash
python3 -m unittest discover -s tests             # all 142 tests (~70 s)
python3 -m unittest discover -s tests -v          # verbose
python3 -m unittest discover -s tests -q          # quiet
python3 -m unittest tests.test_engine             # one module
python3 -m unittest tests.test_learning
python3 -m unittest tests.test_end_to_end         # drives the real CLIs
python3 tests/benchmark_engine.py                 # throughput benchmark
```

```powershell
py -m unittest discover -s tests
py tests\benchmark_engine.py
```

---

## Environment variables

| Variable | Effect |
|---|---|
| `AI2048_START_METHOD` | Force the multiprocessing start method (`fork` or `spawn`). Mainly for exercising the Windows/macOS path on Linux. |
| `DASHBOARD_VERBOSE` | Make the dashboard log every HTTP request |

```bash
AI2048_START_METHOD=spawn python3 -m unittest tests.test_end_to_end
DASHBOARD_VERBOSE=1 python3 server.py
```

```powershell
$env:AI2048_START_METHOD = "spawn"
py -m unittest tests.test_end_to_end
Remove-Item Env:\AI2048_START_METHOD
```

---

## Housekeeping

### Where everything lives

```
checkpoints/<run>/     weights, metadata, snapshots
data/<run>/            history, evaluations, status
data/tables/           rebuildable index caches
data/experiments/      experiment results
```

### Start a run over

```bash
rm -rf checkpoints/default data/default
```

```powershell
Remove-Item -Recurse -Force checkpoints\default, data\default
```

### Reclaim disk

```bash
rm -rf data/tables                       # rebuildable, a few seconds
rm -rf checkpoints/*/snapshots           # frozen weight copies
```

```powershell
Remove-Item -Recurse -Force data\tables
```

See [Checkpoints and Run Data](Checkpoints-and-Run-Data#disk-usage-and-cleanup).

---

## A typical session

```bash
git clone https://github.com/esturisky7-ux/2048-ai.git
cd 2048-ai
python3 train.py --check                                  # confirm it works
python3 train.py --games 20000                            # train
python3 evaluate.py --games 200                           # measure it
python3 evaluate.py --compare random heuristic learned --games 200
python3 server.py --open                                  # watch it play
python3 train.py --resume --workers 2                     # keep going, faster
```

---

## Related

- [Quick Start](Quick-Start) — the short version
- [Training Guide](Training-Guide) · [Evaluating Agents](Evaluating-Agents) · [Dashboard Guide](Dashboard-Guide)
- [`docs/COMMANDS.md`](https://github.com/esturisky7-ux/2048-ai/blob/main/docs/COMMANDS.md) — the in-repo copy
