# Performance and Benchmarks

Every recorded number, with the hardware it came from and what kind of
measurement it is.

> ## Read this first
>
> This page mixes **three different kinds of number**, and confusing them
> produces wrong conclusions:
>
> | Kind | What it measures | Depends on |
> |---|---|---|
> | **Training statistics** | How the agent was doing *while learning* | Training seed, how far the run has got |
> | **Fixed-seed evaluation** | How good a *frozen* agent is | The agent only — games are held constant |
> | **Throughput benchmarks** | How fast *this machine* runs the code | CPU, Python version, OS |
>
> Only the middle one is a statement about an agent's strength.

- [The reference machine](#the-reference-machine)
- [Engine throughput](#engine-throughput)
- [Agent evaluation](#agent-evaluation-fixed-seed)
- [Expectimax depth trade-off](#expectimax-depth-trade-off)
- [Training progress](#training-progress-training-statistics)
- [Training throughput](#training-throughput)
- [Other hardware](#other-hardware-for-scale)
- [Memory and disk](#memory-and-disk)
- [Reproducing these numbers](#reproducing-these-numbers)

---

## The reference machine

Unless a table says otherwise, everything here was measured on:

| | |
|---|---|
| **Machine** | Dell Latitude 3300 |
| **CPU** | Intel Celeron 3865U @ 1.80 GHz, **2 cores** |
| **RAM** | ~8 GB |
| **Graphics** | Integrated — **no dedicated GPU**, and none is used |
| **OS / Python** | Linux, Python 3.12.3 |

This is modest hardware by any standard. **Most machines will be faster** — see
[Other hardware](#other-hardware-for-scale) for a direct comparison. Your
figures will differ with CPU, Python version, operating system, worker count
and, for anything involving the learned agent, how much it has trained, because
a stronger agent plays much longer games.

---

## Engine throughput

*Throughput benchmark — measures the machine, not the agent.*

```
random play, full games        1,200 games/s      141,475 moves/s
```

Per-primitive costs:

```
move LEFT                 1.46 us      is_game_over      3.25 us
move UP (1 transpose)     2.70 us      legal_actions     3.77 us
transpose                 1.15 us      random_spawn      1.61 us
empty_count               0.74 us      max_tile_exp      0.78 us
```

Reproduce with:

```bash
python3 tests/benchmark_engine.py
```

### How it got there

Optimisation was driven by profiling, not guesswork, and each change was
verified to produce bit-identical results before being kept:

| Change | Effect |
|---|---|
| Folding the second transpose into the vertical-move tables | 3.62 µs → **2.29 µs** per vertical move |
| Building spawn positions from row tables instead of a 16-iteration loop | 2.82 µs → **1.63 µs** |
| Testing game-over with row tables rather than constructing all four moves | 5.58 µs → **3.25 µs** |

Together these took random play from **887 to ~1,200 games/s**.
[Architecture](Architecture#precomputed-row-tables) explains the technique.

---

## Agent evaluation (fixed-seed)

*Evaluation results — the numbers that describe how well agents play.*

**100 identical seeded games each**, learned agent after 66,000 training games:

```
agent           games       mean               95% CI    median      best    tile   2048%      g/s
--------------------------------------------------------------------------------------------------
random            100      1,025         [917, 1,133]       912     3,060     256    0.0%   724.39
heuristic         100      4,604       [4,164, 5,044]     4,248    13,696   1,024    0.0%    98.12
expectimax        100     14,584     [13,454, 15,714]    15,400    26,952   2,048   12.0%     1.40
learned           100     54,045     [49,225, 58,865]    52,176   123,748   8,192   89.0%     5.45
```

```bash
python3 evaluate.py --compare random heuristic expectimax learned --games 100
```

The `g/s` column is a throughput measurement of the reference machine, not a
quality measurement.

### The learned agent in detail

A separate, larger **200-game** fixed-seed evaluation of the same 66,000-game
checkpoint (seed 987654):

| Measure | Value | 95% CI |
|---|---|---|
| Mean score | **55,626** | [52,207, 59,045] |
| Median score | 59,012 | — |
| Std dev | 24,669 | — |
| Min / max | 8,752 / 129,032 | — |
| p25 / p75 / p95 | 36,053 / 72,151 / 92,321 | — |
| Mean moves | 2,646 (longest 5,378) | — |
| Reached 1024 | 99.0% | [96.4%, 99.7%] |
| Reached 2048 | **90.5%** | [85.6%, 93.8%] |
| Reached 4096 | 57.0% | [50.1%, 63.7%] |
| Reached 8192 | 2.5% | [1.1%, 5.7%] |

Note the **median above the mean**: a minority of games end early and drag the
average down. Note also the standard deviation, which is nearly half the mean —
that spread is intrinsic to 2048 and is exactly why intervals matter.

Tile rates use **Wilson score intervals**, which stay correct near 0% and 100%;
means use a normal-approximation interval. Methodology:
[Evaluating Agents](Evaluating-Agents#the-statistics).

### Progress of one agent over training

The same run, evaluated at three points on the same seed:

| Games trained | n | Mean score | 95% CI | 2048 rate |
|---|---|---|---|---|
| 10,000 | 150 | 21,961 | [20,478, 23,444] | 34.0% |
| 13,884 | 200 | 25,242 | [23,716, 26,767] | 49.0% |
| 66,000 | 200 | 55,626 | [52,207, 59,045] | 90.5% |

Non-overlapping intervals, so the improvement is measured rather than assumed.

---

## Expectimax depth trade-off

*Evaluation results — but note the small sample.*

```
depth  adaptive  cutoff   mean score   games/s
  1       no      1e-3         5,563     89.0
  2       no      1e-3        11,061      1.71   <- default
  3       no      1e-2        13,997      0.18
  3       no      5e-3        19,735      0.13
  1      yes      1e-3        16,143      0.29
  2      yes      1e-2        15,857      0.10
```

> **6 games per row.** Treat this as an indication of the trade-off, not a
> precise measurement — 6 games of 2048 carries a very wide interval. Re-run any
> row you want to rely on with `--games 50` or more.

The default (depth 2) is the strongest setting that still evaluates a few
hundred games in minutes rather than hours. `--adaptive` at depth 1 is the
standout: nearly three times the fixed depth-1 score, because spending effort
where the board is crowded beats spending it uniformly.

---

## Training progress (training statistics)

*Training statistics — a rolling window measured while the agent was changing.
Not comparable with the evaluation numbers above.*

Recorded during the 66,000-game run shown in the dashboard screenshot, default
`4x6` network:

| Games trained | Rolling mean score | Best tile seen | 2048 rate |
|---|---|---|---|
| 1,000 | 7,858 | 2,048 | 0.1% |
| 5,000 | 15,653 | 2,048 | 14.3% |
| 10,000 | 22,019 | 4,096 | 37.8% |
| 20,000 | 30,665 | 4,096 | 63.9% |
| 30,000 | 37,801 | 8,192 | 75.0% |
| 50,000 | 49,138 | 8,192 | 83.6% |
| 66,000 | 55,208 | 8,192 | 87.5% |

- The rolling 2048 rate passed **50% at about 13,500 games**, roughly 22 minutes
  into the run on the reference machine.
- The full 66,000 games took about **2.5 hours** of active training.
- The all-time best single game scored **172,236** and reached the **8192** tile.
- The agent had **not** stopped improving when the run was stopped.

Comparing these with the evaluation table is instructive: at 66,000 games the
rolling training mean was 55,208 and the 200-game evaluation mean was 55,626 —
close, but that is a coincidence of this particular run, not a rule. They
measure different things on different game sets.

---

## Training throughput

*Throughput benchmark — measures the machine.*

```
fresh 4x6 run, 1 worker:   ~28 games/s    ~12,200 moves/s
fresh 4x6 run, 2 workers:  ~54 games/s    ~21,600 moves/s
strong agent, 1 worker:    ~5-6 games/s   ~14,600 moves/s
```

Controlled measurement, fresh `4x6` run, 600 games:

| Workers | games/s | moves/s | Speed-up |
|---|---|---|---|
| 1 | 28.5 | 12,178 | — |
| 2 | 53.7 | 21,593 | **1.8×** |

**Games per second falls as the agent improves.** A game that reaches 4096 lasts
several thousand moves instead of a few hundred, so the same amount of work
produces fewer completed games. **Moves per second is the honest measure**, and
it stays roughly flat at 12,000–15,000 per core throughout.

That is why a run that looks like it is "slowing down" is usually just getting
better. See [Training Guide](Training-Guide#is-it-working-a-checklist).

---

## Other hardware, for scale

The same engine benchmark on GitHub's CI runners:

```
Dell Latitude 3300 (Celeron 3865U)     1,200 games/s     141,475 moves/s
GitHub windows-latest runner           2,639 games/s     310,971 moves/s
GitHub macos-latest runner (arm64)     3,743 games/s     441,027 moves/s
```

Roughly **2–3× the reference machine**. Training throughput scales similarly, so
every wall-clock figure on this page is close to a worst case rather than a
typical one.

Also worth noting: the complete 142-test suite takes about 73 seconds on the
reference machine, about 70 seconds on the macOS runner, and about 40 seconds
on the Windows runner.

---

## Memory and disk

| Network | Weights | File size |
|---|---|---|
| `4x6` *(default)* | 67.1 M | 268 MB |
| `4x5` | 4.2 M | 17 MB |
| `8x4` | 0.5 M | 2 MB |

Plus roughly 60 MB of engine and index lookup tables per process.

On Linux and macOS the weight file is created **sparse**, so it only occupies
what has actually been written — a `4x6` run typically uses well under 100 MB of
real disk after a few thousand games. On Windows it occupies its full size
immediately. See
[Checkpoints and Run Data](Checkpoints-and-Run-Data#disk-usage-and-cleanup).

---

## Reproducing these numbers

```bash
# engine throughput
python3 tests/benchmark_engine.py

# agent comparison (a couple of minutes, dominated by expectimax)
python3 evaluate.py --compare random heuristic expectimax learned --games 100

# the learned agent in detail (needs a trained checkpoint)
python3 evaluate.py --agent learned --games 200

# worker scaling, from a fresh run
python3 train.py --run bench1 --games 600 --workers 1
python3 train.py --run bench2 --games 600 --workers 2
```

The agent numbers require a comparably trained checkpoint; a fresh run will be
far weaker. Reaching roughly this strength takes about 2.5 hours on the
reference machine, less on most others. See
[Training Guide](Training-Guide#how-long-until-it-is-good).

---

## Related

- [Evaluating Agents](Evaluating-Agents) — the methodology behind the evaluation numbers
- [Agents and Strategy Comparison](Agents-and-Strategy-Comparison) — what each agent does
- [Training Guide](Training-Guide) — reading throughput while training
- [Platform Support](Platform-Support) — what differs between operating systems
