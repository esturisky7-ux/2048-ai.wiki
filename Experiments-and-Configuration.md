# Experiments and Configuration

How to change one thing, measure what it did, and still be able to interpret
the number months later.

- [The configuration system](#the-configuration-system)
- [Every default](#every-default)
- [The experiment framework](#the-experiment-framework)
- [The 18 shipped experiments](#the-18-shipped-experiments)
- [Reward experiments](#reward-experiments)
- [Writing your own experiment](#writing-your-own-experiment)
- [Interpreting results honestly](#interpreting-results-honestly)

---

## The configuration system

Settings are layered, lowest priority first:

```
config/default.json
        ↓  overridden by
a named config file  (--config NAME  or  --config path/to/file.json)
        ↓  overridden by
the config saved with the run being resumed
        ↓  overridden by
command-line flags  (--alpha, --epsilon, …)
```

The **resolved** configuration is saved to `checkpoints/<run>/config.json` when
the run is created, so the exact settings that produced a run can always be
recovered from the run itself.

Merging is recursive, so a config file only needs to state what it changes:

```json
{
  "description": "Learning rate 0.025. Slower but steadier; better very late.",
  "kind": "train",
  "games": 5000,
  "learning": {"alpha": 0.025}
}
```

Everything else comes from `config/default.json`.

```bash
python3 train.py --config alpha-low --run alpha-low     # by name
python3 train.py --config config/experiments/alpha-low.json
python3 train.py --list-experiments                     # names available
```

---

## Every default

From [`config/default.json`](https://github.com/esturisky7-ux/2048-ai/blob/main/config/default.json):

### `learning`

| Key | Default | Meaning |
|---|---|---|
| `alpha` | `0.1` | Learning rate — how far each TD update moves the estimate |
| `alpha_min` | `0.005` | Floor the decay schedule will not go below |
| `alpha_decay` | `1.0` | Geometric decay factor; `1.0` means no decay |
| `alpha_decay_every` | `200000` | Games between decay steps |
| `gamma` | `1.0` | Discount. 1.0 is correct for a finite, undiscounted game |
| `epsilon` | `0.0` | Random-move probability. Off by default — [why](How-the-Learned-AI-Works#why-no-exploration) |

### `reward`

| Key | Default | Meaning |
|---|---|---|
| `score` | `1.0` | Weight on the game's own merge score |
| `milestone` | `0.0` | One-off bonus when a new biggest tile first appears |
| `game_over_penalty` | `0.0` | Subtracted once when the game ends |
| `empty_potential` | `0.0` | Potential-based shaping on empty-cell count |
| `survival` | `0.0` | Flat bonus per surviving move — **farmable**, see below |
| `gamma` | `1.0` | Discount used by the potential-shaping term |

**Every shaping term is off by default.** The default reward is the merge score
and nothing else.

### `training`

| Key | Default | Meaning |
|---|---|---|
| `seed` | `12345` | Tile-spawn seed for training games |
| `report_every` | `200` | Games between progress lines and history rows |
| `checkpoint_every` | `2000` | Games between automatic checkpoints |
| `snapshot_every` | `0` | Games between frozen weight copies; 0 = off |
| `rolling_window` | `1000` | Games in the rolling-statistics window |
| `eval_every` | `20000` | Games between fixed evaluations; 0 = off |
| `eval_games` | `200` | Games per periodic evaluation |

### `evaluation`

| Key | Default | Meaning |
|---|---|---|
| `games` | `1000` | Default evaluation length |
| `seed` | `987654` | **The evaluation seed.** Keeping this fixed is what makes results comparable |

### Top level

| Key | Default | Meaning |
|---|---|---|
| `run` | `"default"` | Run name |
| `tuple_set` | `"4x6"` | Network shape; only settable when a run is created |

---

## The experiment framework

An experiment is a JSON file in `config/experiments/`. Running one trains (or
just evaluates) with that configuration and writes the result **together with
the full resolved config that produced it** to `data/experiments/<name>.json`.

```bash
python3 experiment.py --list                             # what is available
python3 experiment.py --run reward-milestone --games 5000
python3 experiment.py --run-all --games 3000             # everything, in turn
python3 experiment.py --compare                          # table of saved results
python3 experiment.py --run baseline --games 5000 --fresh    # discard any prior run
python3 experiment.py --run baseline --games 5000 --workers 2
```

There are two kinds:

| `kind` | What it does |
|---|---|
| `"train"` *(default)* | Trains a fresh run with the given config for N games, then evaluates it with the fixed procedure |
| `"agent"` | Skips training entirely and just evaluates an agent configuration — used for search depths and evaluator weights |

`--compare` prints a table sorted by evaluation mean:

```
experiment                   trained   eval mean               95% CI    median    tile   2048%     n
-----------------------------------------------------------------------------------------------------
search-depth-1                     0       7,841      [5,486, 10,196]     6,676     512    0.0%     3
```

> **Mind the `n` column.** An experiment run with `--eval-games 3` tells you
> almost nothing — look at the interval width. Use `--games` and `--eval-games`
> large enough that the intervals separate before drawing a conclusion. See
> [Evaluating Agents](Evaluating-Agents#the-statistics).

---

## The 18 shipped experiments

```bash
python3 experiment.py --list
```

### Learning rate and exploration

| Name | Kind | What it tests |
|---|---|---|
| `baseline` | train | Control: pure merge-score reward, alpha 0.1, 4x6 network |
| `alpha-high` | train | Learning rate 0.3. Faster early gains, risks instability later |
| `alpha-low` | train | Learning rate 0.025. Slower but steadier; better very late |
| `alpha-decay` | train | Start at 0.2 and halve every 20k games, floor 0.01 |
| `epsilon-explore` | train | 5% random moves — tests whether explicit exploration helps, given the tile spawns are already stochastic |

### Network shape

| Name | Kind | What it tests |
|---|---|---|
| `tuple-4x5` | train | Smaller 4x5 network (17 MB instead of 268 MB). Learns faster per game early, caps out lower |
| `tuple-8x4` | train | Eight 4-cell tuples (2 MB). Tiny and quick, clearly weaker at the top end |

### Reward shaping

| Name | Kind | What it tests |
|---|---|---|
| `reward-milestone` | train | One-off bonus the first time each new biggest tile appears. Paid once, so it cannot be farmed by sitting still |
| `reward-gameover-penalty` | train | Subtracts a fixed penalty when the game ends, on top of the score reward |
| `reward-empty-shaping` | train | Potential-based shaping on empty-cell count. Policy-invariant by the Ng–Harada–Russell theorem, so it can only change learning *speed*, never the optimum |
| `reward-survival-exploit` | train | **Deliberate reward-exploit demo** — see below |

### Search depth (no training)

| Name | Kind | What it tests |
|---|---|---|
| `search-depth-1` | agent | Expectimax depth 1. Reference point for the sweep |
| `search-depth-2` | agent | Expectimax depth 2 (the default) |
| `search-depth-3` | agent | Expectimax depth 3, looser cutoff to stay affordable. Slow |
| `search-adaptive` | agent | Depth 1 but deepening when the board is crowded. Best measured strength-per-second of the hand-written search |

### Hand-written evaluator weights (no training)

| Name | Kind | What it tests |
|---|---|---|
| `evalfn-corner` | agent | Adds a snake-shaped positional weight pulling big tiles into one corner |
| `evalfn-empty-heavy` | agent | Weights empty cells far more heavily than the default |
| `evalfn-smooth-mobility` | agent | Turns on the smoothness penalty and a mobility bonus, which the default weights leave at zero |

Every shipped config is validated by the test suite — unknown reward keys,
unknown evaluator weights or unknown tuple sets fail the tests rather than
failing at run time.

---

## Reward experiments

The default reward is the merge score alone, because the sum of merge scores
over a game *is* the final score. Optimising it is therefore optimising exactly
what you want, with no proxy.

`reward-survival-exploit` exists to demonstrate what happens when that is not
true. It pays a flat bonus per surviving move, which is **farmable**: the agent
can shuffle tiles back and forth in a half-empty board, collecting reward
forever without building anything. Run it and watch move counts rise while
scores fall.

```bash
python3 experiment.py --run reward-survival-exploit --games 5000
python3 experiment.py --run baseline --games 5000
python3 experiment.py --compare
```

That is a genuinely useful thing to have seen once, because reward hacking is
much easier to recognise afterwards.

By contrast, `reward-empty-shaping` uses **potential-based shaping** — the agent
receives `γ·φ(s') − φ(s)` rather than `φ(s)` directly. Ng, Harada & Russell
(1999) proved this form leaves the optimal policy unchanged, so it can change
how fast learning gets there but never where it ends up. The test suite checks
that the shaping telescopes to zero over a round trip.

Full reasoning:
[`training/reward.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/training/reward.py).

---

## Writing your own experiment

Create `config/experiments/my-test.json`:

```json
{
  "description": "What this tests and what you expect to happen.",
  "kind": "train",
  "games": 5000,
  "eval_games": 200,
  "learning": {"alpha": 0.15, "epsilon": 0.0},
  "reward": {"milestone": 0.02}
}
```

Then:

```bash
python3 experiment.py --run my-test
python3 experiment.py --compare
```

**Conventions worth keeping:**

- A `description` is required by the test suite — write it for someone reading
  the result table months later.
- `kind: "agent"` experiments take an `agent` block instead of training keys:

  ```json
  {
    "description": "Expectimax depth 2 with a corner bonus.",
    "kind": "agent",
    "eval_games": 60,
    "agent": {"name": "expectimax", "depth": 2, "weights": {"corner": 2.0}}
  }
  ```

- Reward keys and evaluator weight names are validated; a typo raises rather
  than being silently ignored.
- Give each experiment a distinct `run` name, or let it default to `exp-<name>`
  so it cannot collide with your main run.
- **Change one thing at a time.** The whole point is attribution.

---

## Interpreting results honestly

1. **Check `n` and the interval before believing anything.** Two experiments
   whose 95% intervals overlap substantially have not been shown to differ.
2. **Keep the evaluation seed fixed.** It is 987654 by default, and holding it
   constant is what makes two experiments comparable.
3. **Train long enough.** Reward and learning-rate effects often reverse
   between 2,000 and 20,000 games — an alpha that looks great early can cap out
   lower.
4. **Prefer the stored config over your memory.** Every result file contains the
   full resolved config; trust that rather than what you think you ran.
5. **A single training run is one sample too.** Different seeds give different
   runs. For a close call, repeat with a different `training.seed`.

---

## Related

- [Training Guide](Training-Guide#learning-parameters) — the same knobs from the CLI
- [Evaluating Agents](Evaluating-Agents) — the measurement methodology
- [Checkpoints and Run Data](Checkpoints-and-Run-Data) — where results are stored
- [Command Reference](Command-Reference#experiments) — every flag
