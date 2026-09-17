# Agents and Strategy Comparison

Four agents ship with this project. All of them take a board and return a
direction; they differ entirely in how they decide. Comparing them is the point
of the exercise, so they are all measured on the **same seeded games**.

- [The headline comparison](#the-headline-comparison)
- [`random`](#random)
- [`heuristic`](#heuristic)
- [`expectimax`](#expectimax)
- [`learned`](#learned)
- [Why learning beats search here](#why-learning-beats-search-here)
- [Search on top of learning](#search-on-top-of-learning)
- [Choosing an agent](#choosing-an-agent)
- [Running the comparison yourself](#running-the-comparison-yourself)

---

## The headline comparison

**100 identical seeded games each**, learned agent after 66,000 training games,
measured on the development laptop:

```
agent           games       mean               95% CI    median      best    tile   2048%      g/s
--------------------------------------------------------------------------------------------------
random            100      1,025         [917, 1,133]       912     3,060     256    0.0%   724.39
heuristic         100      4,604       [4,164, 5,044]     4,248    13,696   1,024    0.0%    98.12
expectimax        100     14,584     [13,454, 15,714]    15,400    26,952   2,048   12.0%     1.40
learned           100     54,045     [49,225, 58,865]    52,176   123,748   8,192   89.0%     5.45
```

Every agent played the *identical* set of games — same starting boards, same
tile spawns, in the same order — so these are differences in play rather than
in luck. The confidence intervals are cleanly separated, so the ordering is a
real result and not a sampling artefact. (The test suite independently asserts
that `random < heuristic < expectimax` holds.)

The `g/s` column is a **speed** measurement of one particular machine, not a
quality measurement. See
[Evaluating Agents](Evaluating-Agents#three-kinds-of-number).

---

## `random`

**Uniformly random legal move. The performance floor.**

It exists so every other number has something to be compared against. It is
also the fastest possible player, which makes it the benchmark for raw engine
throughput.

> mean **1,025** · 95% CI [917, 1,133] · best tile reached in 100 games: **256** · 724 games/s

```bash
python3 evaluate.py --agent random --games 2000
```

Code: [`agents/base.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/agents/base.py)

---

## `heuristic`

**One-ply greedy play using a hand-written board evaluation. No lookahead.**

For each legal move it computes the resulting board and scores it with a
formula a human wrote, then plays the best. The formula rewards:

- **empty cells** — space to manoeuvre
- **available merges** — adjacent equal pairs

and penalises:

- **loss of monotonicity** — rows and columns that are not sorted
- **tile mass** — hoarding junk
- **roughness** — big jumps between adjacent tiles *(available, zero by default)*

Every feature that can be computed from a single line of four cells is
precomputed into a 65,536-entry table at construction, so evaluating a board is
a transpose plus twelve array lookups rather than tens of microseconds of
arithmetic. That matters enormously for `expectimax`, which calls this
evaluator at every leaf.

> mean **4,604** · 95% CI [4,164, 5,044] · best tile in 100 games: **1,024** · 98 games/s

This is the honest baseline for "a person wrote down what they think good play
looks like". It is 4.5× better than random and 12× worse than learning.

```bash
python3 evaluate.py --agent heuristic --games 1000
```

The weights are configurable, and three shipped experiments (`evalfn-corner`,
`evalfn-empty-heavy`, `evalfn-smooth-mobility`) vary them — see
[Experiments and Configuration](Experiments-and-Configuration).

Code: [`agents/heuristic.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/agents/heuristic.py)

---

## `expectimax`

**Depth-limited search that models the game's randomness explicitly.**

This is the classic strong 2048 algorithm. It builds a tree alternating between
two node types:

- **max nodes** — the player chooses the best direction;
- **chance nodes** — the game drops a tile, a 2 with probability 0.9 or a 4
  with probability 0.1, uniformly over the empty cells, and the value is the
  *expectation* over all of those.

Leaves are scored with the `heuristic` evaluator. So the value of a move is a
genuine average over what the game might actually do next, rather than a guess
about the immediate board.

Three mechanisms keep it affordable:

| Mechanism | Effect |
|---|---|
| **Depth limit** (`--depth`) | How many player plies to look ahead. Useful range on modest hardware is 1–3. |
| **Probability cutoff** (`--prob-cutoff`) | Lines whose running probability falls below the threshold are evaluated statically instead of expanded. This is what actually bounds the work — and it makes the effective depth *adaptive for free*, because an open board splits probability many ways and its unlikely lines die off quickly, while a crowded board searches deeper. |
| **Transposition table** | The same position is reached by many move orders; results are memoised per (position, remaining depth). |

> mean **14,584** · 95% CI [13,454, 15,714] · 12% reached 2048 · **1.4 games/s**

Strength against speed, measured at 6 games per setting:

```
depth  adaptive  cutoff   mean score   games/s
  1       no      1e-3         5,563     89.0
  2       no      1e-3        11,061      1.71   <- default
  3       no      1e-2        13,997      0.18
  3       no      5e-3        19,735      0.13
  1      yes      1e-3        16,143      0.29
  2      yes      1e-2        15,857      0.10
```

Two things worth noticing. First, the default (depth 2) is the strongest
setting that still evaluates a few hundred games in minutes rather than hours.
Second, `--adaptive` at depth 1 scores nearly three times the fixed depth-1
number — spending effort where the board is crowded is worth more than spending
it uniformly.

> **Note on sample size:** that table is 6 games per row. Treat it as an
> indication of the trade-off, not as a precise measurement — 6 games of 2048
> carries a very wide interval.

```bash
python3 evaluate.py --agent expectimax --games 50
python3 evaluate.py --agent expectimax --depth 3 --prob-cutoff 5e-3 --games 50
python3 evaluate.py --agent expectimax --adaptive --games 50
```

Code: [`agents/expectimax.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/agents/expectimax.py)

---

## `learned`

**The TD-trained n-tuple value function, playing greedily. No search at all.**

One network evaluation per legal move — at most four per turn, 32 array lookups
each. It picks the move maximising `points scored now + V(resulting board)`,
where `V` was learned from millions of self-played moves.
[How the Learned AI Works](How-the-Learned-AI-Works) explains the method.

> mean **54,045** · 95% CI [49,225, 58,865] · **89% reached 2048** · best game 123,748 with an 8192 tile · 5.5 games/s

Over a larger, separate 200-game fixed-seed evaluation of the same checkpoint:

> mean **55,626** · 95% CI [52,207, 59,045] · median 59,012 · **90.5%** reached 2048 (95% CI [85.6%, 93.8%]) · 57.0% reached 4096 · 2.5% reached 8192

```bash
python3 evaluate.py --agent learned --games 200
```

Requires a trained checkpoint. If you have not trained one,
[train one first](Quick-Start) — 1,000 games takes about a minute.

Code: [`agents/learned.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/agents/learned.py)

---

## Why learning beats search here

The learned agent scores about **3.7× more than depth-2 expectimax while
running about 3.9× faster**. That combination surprises people, so it is worth
being precise about why.

**Expectimax pays for its knowledge every single move.** Its judgement lives in
the hand-written leaf evaluator, which is shallow, so it has to search to
compensate — examining thousands of positions per move to look a couple of
plies further than its evaluator can see. That cost is paid again from scratch
on every move of every game.

**The learned agent paid once, during training.** Its judgement lives in 67
million weights that have absorbed millions of moves of experience. Looking up
that judgement is 32 array reads. It does not need to search two plies ahead,
because its one-ply evaluation is already better than expectimax's two-ply
evaluation.

Put another way: expectimax is compute-bound at *play* time, and the learned
agent is compute-bound at *training* time. Training is a one-off, so its cost
amortises to nothing.

There is also a ceiling effect. Deepening expectimax helps — depth 3 with a
tight cutoff reaches 19,735 — but the cost grows far faster than the strength,
and it is still a third of what greedy learned play achieves.

---

## Search on top of learning

The two approaches are not exclusive. `--depth` on the learned agent wraps an
expectimax search around the **learned** value function instead of the
hand-written one:

```bash
python3 evaluate.py --agent learned --depth 2 --games 50
```

This is stronger than either component and correspondingly slower. It is also
available in the dashboard's live viewer, where the search-depth selector
appears for both `learned` and `expectimax`.

Depth 1 *is* the plain trained policy; anything above 1 is search.

---

## Choosing an agent

| You want | Use |
|---|---|
| A baseline for comparison | `random` |
| To see what hand-written rules achieve | `heuristic` |
| To watch a classical search player think | `expectimax --depth 2` (or `--depth 3` for strength) |
| The strongest play per second | `learned` |
| The strongest play regardless of time | `learned --depth 2` |
| To benchmark raw engine speed | `random`, or `tests/benchmark_engine.py` |

---

## Running the comparison yourself

```bash
python3 evaluate.py --compare random heuristic expectimax learned --games 100
```

On the development laptop this takes a couple of minutes, dominated entirely by
expectimax. For a faster version, drop expectimax:

```bash
python3 evaluate.py --compare random heuristic learned --games 200
```

Both print a table with means, 95% confidence intervals, medians, best scores,
highest tiles, 2048 rates and games/s. The methodology — why the same seeds
matter and how the intervals are computed — is in
[Evaluating Agents](Evaluating-Agents).

---

## Related

- [How the Learned AI Works](How-the-Learned-AI-Works) — the learning method
- [Evaluating Agents](Evaluating-Agents) — the measurement methodology
- [Performance and Benchmarks](Performance-and-Benchmarks) — every recorded number
- [Dashboard Guide](Dashboard-Guide#live-game-viewer) — watching two agents side by side
