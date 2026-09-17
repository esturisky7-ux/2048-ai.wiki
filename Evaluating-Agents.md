# Evaluating Agents

How to measure how good an agent is, in a way that survives scrutiny.

- [Why a separate evaluation harness](#why-a-separate-evaluation-harness)
- [Three kinds of number](#three-kinds-of-number)
- [Running an evaluation](#running-an-evaluation)
- [Reading the report](#reading-the-report)
- [The statistics](#the-statistics)
- [Comparing agents](#comparing-agents)
- [Evaluating snapshots](#evaluating-snapshots)
- [Choosing the number of games](#choosing-the-number-of-games)
- [Saving results](#saving-results)
- [Common mistakes](#common-mistakes)

---

## Why a separate evaluation harness

Training statistics are a moving target. While they are being collected:

- the agent is changing after every single move;
- online updates add noise to the very games being measured;
- the rolling average lags behind the current policy;
- and the games are whatever the training seed happened to produce.

So "the rolling mean was 55,208" answers *is it improving right now?* but not
*how good is this agent?* — and it cannot answer *is version B better than
version A?* at all.

Evaluation fixes all of that by doing two things:

1. **Freezing the policy.** No learning happens during evaluation.
2. **Replaying the same seeded games every time.** Game *i* of an evaluation is
   always the same game, derived deterministically from the evaluation seed.

Two evaluations then differ *only* because the agents differ. That is what
makes "did this change help?" an answerable question.

---

## Three kinds of number

This project produces three different sorts of performance figure, and mixing
them up is the easiest way to draw a wrong conclusion.

| Kind | Where it comes from | What it is good for | What it is **not** good for |
|---|---|---|---|
| **Training statistics** | The rolling window on the progress line and the dashboard charts | Watching progress live; spotting that something is broken | Quoting as an agent's strength; comparing two runs |
| **Fixed-seed evaluation** | `evaluate.py`, and `--eval-every` during training | Comparing agents, versions and configurations | Measuring speed of the machine |
| **Throughput benchmarks** | `tests/benchmark_engine.py`, games/s and moves/s | Comparing hardware and implementations | Saying anything about how *well* an agent plays |

[Performance and Benchmarks](Performance-and-Benchmarks) keeps all three
clearly separated.

---

## Running an evaluation

```bash
python3 evaluate.py --games 200
```

By default this evaluates the `learned` agent from the `default` run. Pick
another agent or run:

```bash
python3 evaluate.py --agent heuristic --games 1000
python3 evaluate.py --agent expectimax --games 50
python3 evaluate.py --games 200 --run bigrun
```

Expectimax is slow — about 1.4 games/s on the development laptop — so keep its
game count small. See
[Agents and Strategy Comparison](Agents-and-Strategy-Comparison).

---

## Reading the report

A real run against the recorded 66,000-game checkpoint:

```
agent            learned  (depth 1)  [66,000 games trained]
games            200   seed 987654   37.6s   (5.32 games/s)

mean score         55,626.2   95% CI [52,207, 59,045]
median score       59,012.0
std dev            24,669.3
min / max             8,752 / 129,032
p25 / p75 / p95  36,053 / 72,151 / 92,321
mean moves          2,645.8   (longest 5,378)
highest tile          8,192   median 4,096

tile             rate      95% CI
  1,024         99.00%   [96.43%, 99.73%]
  2,048         90.50%   [85.64%, 93.83%]
  4,096         57.00%   [50.07%, 63.67%]
  8,192          2.50%   [ 1.07%,  5.72%]
```

Line by line:

- **`seed 987654`** — the evaluation seed. Same seed, same 200 games, every
  time. Change it with `--seed` to get a different but equally fixed set.
- **`5.32 games/s`** — a *speed* measurement of this machine, not a quality
  measurement. It belongs with the benchmarks, not the scores.
- **mean vs median** — 2048 scores are strongly skewed. Here the median
  (59,012) is *above* the mean (55,626), because a minority of games end early
  and drag the average down. Quoting only one of them hides that.
- **std dev 24,669** — the spread is enormous relative to the mean. This is
  intrinsic to 2048, and it is why a single game proves nothing.
- **min / max** — the worst game scored 8,752 and the best 129,032, from the
  *same* agent. Anyone quoting a best-ever score is quoting luck.
- **percentiles** — p25/p75/p95 describe the shape the mean cannot.
- **tile rates** — the share of games reaching each milestone, with intervals.

---

## The statistics

### Mean score: normal-approximation interval

The 95% confidence interval on the mean is `mean ± 1.96 × standard error`,
where the standard error is the sample standard deviation divided by √n.
Individual scores are badly skewed, but the *mean* of a few hundred of them is
approximately normal by the central limit theorem, so this interval is sound
even though the underlying distribution is not.

Read it as: *if this evaluation were repeated with different games, the mean
would land in this range about 95% of the time.*

### Tile rates: Wilson score intervals

Tile achievement rates are proportions, and the usual normal approximation
misbehaves badly near 0% and 100% — it happily produces bounds below 0 or above
1, which are nonsense. This project uses **Wilson score intervals** instead,
which stay inside `[0, 1]` and remain sensible with small counts.

You can see the effect in the report above: the 8192 rate is 2.5%, and its
interval is `[1.07%, 5.72%]` — asymmetric, entirely positive, and honest about
how little 5 successes out of 200 pins down.

### What this means in practice

Two agents whose intervals **overlap substantially** have not been shown to
differ. If you want to claim an improvement, either:

- raise `--games` until the intervals separate, or
- report the overlap honestly.

---

## Comparing agents

```bash
python3 evaluate.py --compare random heuristic expectimax learned --games 100
```

```
same 100 seeded games for every agent (seed 987654)

agent           games       mean               95% CI    median      best    tile   2048%      g/s
--------------------------------------------------------------------------------------------------
random            100      1,025         [917, 1,133]       912     3,060     256    0.0%   724.39
heuristic         100      4,604       [4,164, 5,044]     4,248    13,696   1,024    0.0%    98.12
expectimax        100     14,584     [13,454, 15,714]    15,400    26,952   2,048   12.0%     1.40
learned           100     54,045     [49,225, 58,865]    52,176   123,748   8,192   89.0%     5.45
```

**Every agent plays the identical set of games.** Same starting boards, same
tile spawns, in the same order. Differences are differences in play, not in
luck — which matters enormously given how wide the score distribution is.

Note that the intervals here are cleanly separated, so the ordering
`random < heuristic < expectimax < learned` is a real result rather than an
artefact of sampling. (The test suite independently asserts that the first
three keep that order.)

`--compare` prints the table but does not append to the run's evaluation log;
single-agent `learned` evaluations do, unless you pass `--no-save`.

---

## Evaluating snapshots

If you trained with `--snapshot-every N`, you can measure an agent against its
own younger self on identical games:

```bash
python3 evaluate.py --agent learned --games 200 \
    --checkpoint checkpoints/default/snapshots/games-000025000.f32
python3 evaluate.py --agent learned --games 200 \
    --checkpoint checkpoints/default/snapshots/games-000050000.f32
```

This is the cleanest demonstration that training is doing something, because
everything except the weights is held constant.

The recorded `default` run has two evaluations in its log, showing exactly that
progression on the same seed (987654):

| Games trained | n | Mean score | 95% CI | 2048 rate |
|---|---|---|---|---|
| 10,000 | 150 | 21,961 | [20,478, 23,444] | 34.0% |
| 13,884 | 200 | 25,242 | [23,716, 26,767] | 49.0% |
| 66,000 | 200 | 55,626 | [52,207, 59,045] | 90.5% |

---

## Choosing the number of games

| `--games` | Use for |
|---|---|
| 25–50 | A quick sanity check that something changed |
| 100–200 | Normal comparison; intervals are usually tight enough |
| 500–1,000 | Publishing a number, or separating two close agents |

Cost scales with agent speed, which varies by more than 500× across the four
agents. Sensible budgets on the development laptop:

- `random` — thousands of games in seconds
- `heuristic` — 1,000 games in ~10 seconds
- `learned` — 200 games in ~40 seconds
- `expectimax` — 50 games in ~35 seconds

---

## Saving results

```bash
python3 evaluate.py --games 500 --out results.json   # full JSON, including the histogram
python3 evaluate.py --games 500 --no-save            # don't append to the run's log
python3 evaluate.py --games 500 --seed 4242          # a different fixed game set
python3 evaluate.py --games 500 --quiet              # no progress line
```

Single-agent `learned` evaluations are appended to
`data/<run>/evaluations.jsonl` by default, which is what the dashboard's
evaluation points are drawn from. See
[Checkpoints and Run Data](Checkpoints-and-Run-Data#datarun).

---

## Common mistakes

**Quoting a best-ever score.** The recorded agent's best game was 129,032 and
its worst was 8,752, from the same 200 games. Report the mean or median with an
interval.

**Comparing evaluations run with different seeds.** Different seed means a
different set of games. Keep `--seed` fixed when comparing, which is the
default.

**Comparing a training mean with an evaluation mean.** They measure different
things on different game sets. The recorded run's rolling training mean at
66,000 games was 55,208 and its 200-game evaluation mean was 55,626 — close
here, but there is no guarantee of that in general, and they are not
interchangeable.

**Treating one evaluation as exact.** It is a sample. That is what the interval
is telling you.

**Forgetting search depth.** `--depth 2` on the learned agent is a *different
agent* — a search on top of the learned values. Always report the depth; the
header line does.

---

## Related

- [Agents and Strategy Comparison](Agents-and-Strategy-Comparison) — what each agent does
- [Performance and Benchmarks](Performance-and-Benchmarks) — all recorded numbers
- [Experiments and Configuration](Experiments-and-Configuration) — automating a comparison
- [Command Reference](Command-Reference#evaluating) — every flag
