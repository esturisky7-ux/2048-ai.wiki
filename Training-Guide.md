# Training Guide

How to run, steer, stop and resume a training session — and how to tell whether
it is going well.

- [What training actually does](#what-training-actually-does)
- [Starting a run](#starting-a-run)
- [Reading the progress line](#reading-the-progress-line)
- [Stopping safely](#stopping-safely)
- [Resuming](#resuming)
- [Named runs](#named-runs)
- [Choosing a network size](#choosing-a-network-size)
- [Using multiple workers](#using-multiple-workers)
- [Learning parameters](#learning-parameters)
- [Periodic evaluation and snapshots](#periodic-evaluation-and-snapshots)
- [How long until it is good?](#how-long-until-it-is-good)
- [Is it working? A checklist](#is-it-working-a-checklist)

---

## What training actually does

The agent plays 2048 against itself, over and over. After every move it adjusts
its own estimate of how much score a position is worth, using the difference
between what it predicted and what actually happened. No human strategy is
encoded anywhere: nothing tells it to keep big tiles in a corner, and it works
that out because corner-keeping positions turn out to be worth more score.

The algorithm is TD(0) on afterstates with an n-tuple value network;
[How the Learned AI Works](How-the-Learned-AI-Works) explains it from scratch.

---

## Starting a run

```bash
python3 train.py --games 20000
```

That trains 20,000 games into the run named `default` and stops. To train until
you interrupt it, omit `--games` (or pass `--games 0`):

```bash
python3 train.py
```

The first run creates `checkpoints/default/` and `data/default/`, plus a
one-time lookup-table cache in `data/tables/` that takes a few seconds to build
and is reused by every later process.

---

## Reading the progress line

A line is printed every 200 games by default:

```
games       600 |  28.5 g/s  12178 mv/s | a=0.1000 | mean    6,702 med    6,498 best   17,284 | tile 1,024 | 512  65.8% 1k  13.7% 2k   0.0% 4k   0.0%
```

| Field | Meaning |
|---|---|
| `games 600` | total games this run has ever played, not just this session |
| `28.5 g/s` | games per second, smoothed |
| `12178 mv/s` | **moves** per second — the honest throughput number |
| `a=0.1000` | current learning rate (alpha) |
| `mean` / `med` | mean and median score over the last 1,000 games (the rolling window) |
| `best` | best single score ever recorded for this run |
| `tile 1,024` | largest tile seen in the rolling window |
| `512 65.8% …` | share of recent games that reached each milestone tile |

**These are training statistics, not evaluation results.** They come from games
the agent played while it was still changing, with its own online updates in
the loop. They are the right thing to watch minute to minute, and the wrong
thing to quote as "how good is this agent" — for that, freeze it and use
[Evaluating Agents](Evaluating-Agents).

Expect games/s to *fall* as the agent improves: a game that reaches 4096 lasts
several thousand moves instead of a few hundred. Moves/s is the number that
stays roughly flat.

Quieter output:

```bash
python3 train.py --games 20000 --report-every 2000   # fewer lines
python3 train.py --games 20000 --quiet               # none at all
```

---

## Stopping safely

**Press Ctrl-C.** The trainer finishes the current game, writes a checkpoint and
exits:

```
stopping after the current game; checkpointing (Ctrl-C again to force quit)

stopped at 1,539 games (439 this session). checkpoint saved to checkpoints/default/meta.json
```

A second Ctrl-C exits immediately, losing only the games since the last
automatic checkpoint (every 2,000 games by default). This works identically on
Linux, macOS and Windows.

Training also checkpoints on a schedule, so a power cut costs at most one
checkpoint interval. See
[Checkpoints and Run Data](Checkpoints-and-Run-Data#crash-safety).

---

## Resuming

```bash
python3 train.py --resume
```

continues the `default` run from its exact saved game count, with the
configuration it was created with. Resuming restores the game counter, all-time
records, the learning-rate schedule and the tile statistics, so the progress
line picks up exactly where it left off.

Train a fixed number of additional games:

```bash
python3 train.py --resume --games 20000
```

`--games` always means *this session's* games, never a lifetime total.

Resume a named run:

```bash
python3 train.py --resume --run bigrun --games 20000
```

If the checkpoint does not exist, the command fails cleanly and tells you how
to create one. If you try to resume a run with a different network shape, it
refuses rather than silently producing nonsense.

---

## Named runs

A **run** is one training experiment with its own weights, statistics and
history. Runs are independent; you can have as many as disk allows.

```bash
python3 train.py --games 20000 --run bigrun
python3 train.py --games 20000 --run experiment-a --alpha 0.05
python3 train.py --list-runs
```

```
run                            games   best score  best tile  tuple set
default                       66,000      172,236      8,192  4x6
```

The dashboard's run selector switches between them, and `evaluate.py --run
NAME` evaluates a specific one.

---

## Choosing a network size

```bash
python3 train.py --games 20000 --tuple-set 4x5
```

| `--tuple-set` | Weights | File | Character |
|---|---|---|---|
| `4x6` *(default)* | 67.1 M | 268 MB | strongest; what the recorded results used |
| `4x5` | 4.2 M | 17 MB | learns fast early, caps out lower |
| `8x4` | 0.5 M | 2 MB | tiny and quick; good for trying things out |

**This can only be set when a run is created.** An existing run cannot change
shape, because the weight file's length is determined by it. To compare shapes,
create separate runs — or use the shipped `tuple-4x5` and `tuple-8x4`
experiments (see [Experiments and Configuration](Experiments-and-Configuration)).

---

## Using multiple workers

```bash
python3 train.py --resume --workers 2
```

Workers are separate processes that all play games and all update **one shared
weight table** held in a memory-mapped file. Nothing sends weights between
processes and nothing locks them: an update touches a few dozen of tens of
millions of entries, so collisions are rare and the occasional lost update is
small noise next to the TD error itself. This is the Hogwild! scheme;
[Architecture](Architecture#multiprocessing-and-worker-training) has the
details.

Measured on the development laptop (2 cores), fresh `4x6` run, 600 games:

| Workers | games/s | moves/s | Speed-up |
|---|---|---|---|
| 1 | 28.5 | 12,178 | — |
| 2 | 53.7 | 21,593 | **1.8×** |

Use at most one worker per CPU core. `train.py` prints a warning if you ask for
more than the machine has, because oversubscribing is usually slower.

**Trade-off to know about:** with a single worker a run is bit-for-bit
reproducible from its seed. With several, the games are still seeded, but
weight updates interleave between processes, so a rerun is statistically
identical rather than literally identical.

On Windows and macOS each worker spends a few seconds building lookup tables at
start-up, because those platforms use `spawn` instead of `fork`. This is a
one-time cost per session; see [Platform Support](Platform-Support).

---

## Learning parameters

The defaults in `config/default.json` are the ones the recorded results used
and are a good place to stay unless you are running an experiment.

| Flag | Default | What it does |
|---|---|---|
| `--alpha` | `0.1` | Learning rate: how far each update moves the estimate. Higher learns faster and risks instability. |
| `--alpha-decay` | `1.0` (off) | Geometric decay factor applied every `alpha_decay_every` games (200,000 by default), with a floor of `alpha_min` (0.005). |
| `--epsilon` | `0.0` (off) | Probability of a random move. **Deliberately off** — see below. |
| `--gamma` | `1.0` | Discount. 1.0 is correct for 2048: the game is finite and a late point is worth as much as an early one. |
| `--seed` | `12345` | Tile-spawn seed for training games. |

```bash
python3 train.py --games 20000 --alpha 0.05
python3 train.py --games 20000 --alpha-decay 0.5
python3 train.py --games 20000 --epsilon 0.01
```

**Why exploration is off by default.** It looks like an oversight and is not.
The random tile spawns already push the agent into new situations constantly,
and a single random move late in a game can destroy a structure that took a
thousand moves to build. The knob exists so you can measure that claim yourself
— the shipped `epsilon-explore` experiment does exactly that.

**Rewards.** The default reward is the game's own merge score and nothing else,
because the sum of merge scores over a game *is* the final score. Shaping terms
are available but off; `training/reward.py` documents which ones are farmable
exploits and why. See
[Experiments and Configuration](Experiments-and-Configuration#reward-experiments).

---

## Periodic evaluation and snapshots

Training statistics drift as the agent changes. To get comparable numbers *while*
training, run the fixed evaluation periodically:

```bash
python3 train.py --games 50000 --eval-every 10000 --eval-games 200
```

Each evaluation freezes the policy, replays the same seeded games, appends the
result to `data/<run>/evaluations.jsonl`, and shows up as a point on the
dashboard's score chart. The default configuration does this every 20,000 games
with 200 games.

Evaluation costs real time — 200 games of a strong agent is about 40 seconds on
the development laptop — so keep `--eval-games` modest during long runs.

**Snapshots** freeze a copy of the weights so an agent can be compared with its
own younger self:

```bash
python3 train.py --games 100000 --snapshot-every 25000
python3 evaluate.py --agent learned \
    --checkpoint checkpoints/default/snapshots/games-000025000.f32 --games 200
```

Each snapshot is a full copy of the weight file (268 MB for `4x6`), so use a
generous interval.

Evaluate the current checkpoint once, without training:

```bash
python3 train.py --evaluate-now --eval-games 500
```

---

## How long until it is good?

Measured during the recorded 66,000-game run on the development laptop
(Celeron 3865U, 2 cores), default `4x6` network. These are **rolling training
statistics**, not fixed-seed evaluations:

| Games trained | Rolling mean score | Best tile seen | 2048 rate |
|---|---|---|---|
| 1,000 | 7,858 | 2,048 | 0.1% |
| 5,000 | 15,653 | 2,048 | 14.3% |
| 10,000 | 22,019 | 4,096 | 37.8% |
| 20,000 | 30,665 | 4,096 | 63.9% |
| 30,000 | 37,801 | 8,192 | 75.0% |
| 50,000 | 49,138 | 8,192 | 83.6% |
| 66,000 | 55,208 | 8,192 | 87.5% |

The rolling 2048 rate passed 50% at about 13,500 games — roughly 22 minutes
into that run on that laptop. The full 66,000 games took about 2.5 hours of
active training, and the agent had **not** stopped improving when it was
stopped.

Your wall-clock times will differ; the GitHub CI runners are roughly 2–3× faster
at the raw engine benchmark. See
[Performance and Benchmarks](Performance-and-Benchmarks).

---

## Is it working? A checklist

**Good signs**

- The rolling mean score rises steadily over thousands of games.
- Milestone percentages climb: 512 first, then 1024, then 2048.
- The best tile in the window steps up: 1024 → 2048 → 4096.
- Moves/s stays roughly flat even as games/s falls.

**Not actually problems**

- *Games/s is dropping.* Expected — better play means longer games.
- *The score is flat for a few hundred games.* The rolling window is 1,000 games
  wide; look over tens of thousands.
- *A terrible game occasionally.* 2048 is stochastic; the distribution is wide.
  That is exactly why evaluation reports confidence intervals.

**Real problems** → [Troubleshooting](Troubleshooting)

---

## Related

- [Evaluating Agents](Evaluating-Agents) — measuring an agent properly
- [Checkpoints and Run Data](Checkpoints-and-Run-Data) — what is on disk
- [Experiments and Configuration](Experiments-and-Configuration) — changing one thing and measuring it
- [Command Reference](Command-Reference#training) — every flag
