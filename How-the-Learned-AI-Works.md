# How the Learned AI Works

The learning agent in this project uses **TD(0) learning on afterstates with an
n-tuple value network**. That sentence is four ideas stacked together. This page
unpacks each one, assuming you can read code but not that you know any machine
learning.

- [The problem](#the-problem)
- [Idea 1: guess what a position is worth](#idea-1-guess-what-a-position-is-worth)
- [Idea 2: afterstates](#idea-2-afterstates)
- [Idea 3: TD(0)](#idea-3-td0)
- [Idea 4: the n-tuple network](#idea-4-the-n-tuple-network)
- [Putting it together](#putting-it-together)
- [Why no neural network](#why-no-neural-network)
- [Why no exploration](#why-no-exploration)
- [Why the reward is just the score](#why-the-reward-is-just-the-score)
- [What it learns, in practice](#what-it-learns-in-practice)
- [Where the code is](#where-the-code-is)

---

## The problem

Each turn you choose one of four directions. Every tile slides that way, equal
tiles merge and add their new value to your score, and then **the game drops a
new tile in a random empty cell** — a 2 with probability 0.9, a 4 with
probability 0.1. You keep going until no move changes the board.

Two things make this hard for a program:

1. **You cannot search your way out of it cheaply.** After your move the game
   has up to 30 possible replies (15 empty cells × two tile values), so the
   tree explodes. Searching properly is expensive — the `expectimax` agent in
   this project manages about 1.4 games per second.
2. **Good play is about structure, not points.** Grabbing merges greedily
   wrecks the board. The winning idea — keep your largest tile in a corner and
   maintain a descending chain — pays off hundreds of moves later.

The learned agent solves both by *not searching at all*. It learns a good
enough sense of what a position is worth that one step of lookahead is enough.

---

## Idea 1: guess what a position is worth

The agent keeps a function

```
V(board)  →  "how much more score I expect to earn from here"
```

At the start it has no idea, so `V` returns 0 for everything.

To choose a move, it computes the board each legal move would produce and picks
the best of

```
value of a move  =  points this move's merges score right now  +  V(resulting board)
```

That is one evaluation per legal move, at most four per turn. No tree, no
recursion. All the intelligence lives in `V`.

The whole trick is that `V` gets better by playing.

---

## Idea 2: afterstates

A single turn actually has two halves:

```
state s  ──you slide──►  afterstate s'  ──game drops a tile──►  next state s''
         (deterministic)                 (random)
```

The **afterstate** `s'` is the board after your slide but *before* the game
reacts. It is the only board your decision fully determines.

This project learns `V` of **afterstates**, and that choice is the single most
important design decision in it. Two consequences:

**Randomness is pushed out of what is being learned.** The value of an
afterstate is a property of your decision alone. If you learned values of
ordinary states instead, every value would be blurred by which tile the game
happened to drop.

**Choosing a move needs no model of the dice.** Comparing two moves means
comparing two afterstates directly. A state-value formulation would have to
average `V` over every possible spawn — up to 30 evaluations per move instead
of one — and the average would be noisier.

---

## Idea 3: TD(0)

Now, how does `V` improve?

Play a move from state `s`, landing in afterstate `s'` that you valued at
`V(s')`. The game drops a tile, giving state `s''`. From there you pick your
best move, which scores `r'` points immediately and lands in afterstate `s''`
worth `V(s'')`.

So *after the fact*, a better estimate of what `s'` was worth is:

```
r' + V(s'')
```

because it contains one extra step of real experience — actual points actually
scored — instead of pure guesswork.

The difference between the two is the **TD error**:

```
TD error  =  ( r' + γ·V(s'') )  −  V(s')
              └──── what happened ────┘    └─ what you predicted ─┘
```

and learning is simply nudging the old guess towards the new one:

```
V(s')  ←  V(s')  +  α · TD error
```

- **α (alpha)**, `0.1` by default, is how far to move. Moving all the way would
  throw away everything learned so far; moving zero would learn nothing.
- **γ (gamma)** is `1.0`, and that is correct rather than a simplification:
  2048 ends, and a point scored on move 3,000 is worth exactly as much as a
  point scored on move 3.

This is **TD(0)**: temporal-difference learning with a one-step lookahead. The
"(0)" means it looks exactly one step ahead before correcting itself.

### The rule that teaches survival

When the game ends there is no next position, so the target is just the
terminal reward — **0** by default. The final afterstate gets dragged down
towards zero.

That one line is why the agent learns to survive. Nobody encodes "stay alive".
Positions that tend to precede death acquire low values simply because the
score that follows them is nothing, and the agent stops choosing them.

---

## Idea 4: the n-tuple network

`V` cannot be a lookup table over whole boards — there are astronomically many.
It also does not need to be a neural network. Instead it is a **sum over small
cell patterns**.

A **tuple** is a fixed set of board cells. The default `4x6` set uses four
6-cell patterns:

```
 cell numbering        tuple A: 0,1,2,3,4,5      tuple C: 0,1,2,4,5,6
 0  1  2  3            ┌───────────┐             ┌────────┐
 4  5  6  7            │■  ■  ■  ■ │             │■  ■  ■ │·
 8  9 10 11            │■  ■  ·  · │             │■  ■  ■ │·
12 13 14 15            └───────────┘             └────────┘
                       (a 6-cell strip)          (a 2×3 block)
```

Each tuple owns its own table of weights, indexed by the exact tile values in
its cells. For a 6-cell tuple the index packs six 4-bit exponents into 24 bits,
so that table has 16⁶ = 16.7 million entries.

```
V(board) = Σ over tuples:  weight_table[ index of those cells' contents ]
```

and a TD update adds the same small delta to each entry that was looked up. It
really is that simple — **the model is linear**, and the "features" are just
"this exact pattern of tiles appeared in these exact cells".

### Symmetry sharing

A 2048 board has no intrinsic orientation: a pattern that is good in the
top-left is equally good rotated or mirrored. So every tuple is evaluated under
all **8 symmetries of a square** (4 rotations × 2 reflections) into the *same*
weight table.

That multiplies the effective training data by eight at zero memory cost, and
it means 4 tuples × 8 symmetries = **32 lookups per board evaluation**.

Because one update touches 32 weights, `α` is divided by 32 internally — so the
configured `alpha` means "how far `V(s')` moves towards its target", not "how
much each individual weight changes".

### Size

| Tuple set | Tuples | Weights | File |
|---|---|---|---|
| `4x6` *(default)* | 4 × 6 cells | 67,108,864 | 268 MB |
| `4x5` | 4 × 5 cells | 4,194,304 | 17 MB |
| `8x4` | 8 × 4 cells | 524,288 | 2 MB |

The weights are `float32` in a memory-mapped file, which is what lets several
training processes share one copy and lets a checkpoint flush only the pages
that changed. See [Architecture](Architecture#the-n-tuple-network).

---

## Putting it together

The complete loop, once per move:

```
        ┌──────────────────────────────────────────────────┐
        │                                                  │
   board s                                                 │
        │                                                  │
        ├─ for each legal move a:                          │
        │     compute afterstate, score gained             │
        │     value = gained + V(afterstate)               │  32 lookups each
        │                                                  │
   pick the best  ──►  afterstate s'                       │
        │                                                  │
        │  ┌─── TD update on the PREVIOUS afterstate ──────┤
        │  │    V(prev) += α · [ gained + V(s') − V(prev) ]│  32 additions
        │  └───────────────────────────────────────────────┘
        │
   game drops a random tile  ──►  new board
        │
        └──────────────────────────────────────────────────┘
```

At game over, the last afterstate is updated towards 0 and the game restarts.

That is the entire learning algorithm. There is no replay buffer, no target
network, no optimiser state, no gradient clipping — none of the machinery that
exists to keep deep reinforcement learning from falling over. A linear model
with a fixed feature map does not need it.

---

## Why no neural network

On this specific problem an n-tuple network is both **faster and stronger**, so
a neural network would be a worse tool chosen for fashion.

- **Cost per update.** One evaluation is 32 array reads; one update is 32
  additions. Even a small MLP needs matrix multiplies, activations, a backward
  pass and an optimiser step. On a GPU-less dual-core CPU that is roughly two
  orders of magnitude more work per update — and since learning quality is
  driven by how many updates you can afford, that is not a small difference.
- **The structure already fits.** 2048's value function is dominated by *local*
  configurations: a monotone strip along an edge, a big tile wedged in a corner,
  a pair ready to merge. An n-tuple network is exactly a linear model over those
  local patterns. A dense network would have to discover that structure; here it
  is handed over.
- **Stability.** A linear model with fixed features cannot diverge the way a
  bootstrapped nonlinear approximator can.
- **It is what actually works.** The strongest published 2048 agents use n-tuple
  networks, not deep nets (Szubert & Jaśkowski 2014; Wu et al. 2014).

The price is memory — 268 MB of weights for something a neural network might
express in a few hundred kilobytes of parameters. On any modern machine that is
an easy trade, and the file is created sparse on Linux and macOS so it only
grows as positions are actually visited.

---

## Why no exploration

Reinforcement learning usually needs deliberate exploration — ε-greedy, taking
a random action some fraction of the time — or the agent never discovers
anything outside its current habits. Here `epsilon` defaults to **0**.

That is deliberate, for two reasons:

1. **The environment already explores for you.** The random tile spawn means
   two games from the same policy diverge immediately and visit completely
   different positions. There is no risk of the agent seeing the same trajectory
   twice.
2. **Random moves are unusually destructive in 2048.** One arbitrary move late
   in a game can break a structure that took a thousand moves to build, and the
   agent then learns from a catastrophe it would never have caused itself.

The knob exists so you can test the claim rather than take it on faith — the
shipped `epsilon-explore` experiment trains with 5% random moves specifically
to measure the effect. See
[Experiments and Configuration](Experiments-and-Configuration).

---

## Why the reward is just the score

The default reward is the game's own merge score and **nothing else**, because
the sum of merge scores over a game *is* the final score. Maximising expected
return is therefore literally maximising expected score, with no proxy and no
mismatch between what you optimise and what you want.

Every other tempting signal has a failure mode, and `training/reward.py`
documents them:

| Tempting signal | What goes wrong |
|---|---|
| Bonus per move survived | Rewards stalling — shuffle tiles forever and farm reward without building anything |
| Bonus for empty cells | Rewards *not merging*; an agent can hold a near-empty board indefinitely |
| Bonus for holding a big tile | Rewards sitting still — so milestones here are paid **once**, when the tile is first created |
| Corner or monotonicity bonuses | Hands the agent the strategy instead of letting it find one, which defeats the exercise |

The shaping terms that *are* offered are implemented as **potential-based
shaping** (the agent receives `γ·φ(s') − φ(s)`), which Ng, Harada & Russell
(1999) proved leaves the optimal policy unchanged — it can change how fast
learning gets there but never where it ends up. The test suite checks that the
shaping telescopes to zero over a round trip.

One shipped experiment, `reward-survival-exploit`, deliberately turns on the
farmable survival reward so you can watch the failure happen: move counts rise
while scores fall.

---

## What it learns, in practice

Nothing in the code mentions corners, monotonicity, snakes or chains. What
emerges from pure score maximisation, measured on the recorded run:

| Games trained | Rolling mean score | 2048 rate |
|---|---|---|
| 1,000 | 7,858 | 0.1% |
| 10,000 | 22,019 | 37.8% |
| 30,000 | 37,801 | 75.0% |
| 66,000 | 55,208 | 87.5% |

Watch it play in the [dashboard](Dashboard-Guide#live-game-viewer) and the
strategy is unmistakable: it parks its largest tile in a corner, keeps a
descending chain along one edge, and refuses merges that would break the
structure — all of which it worked out because those positions turned out to be
worth more points.

Frozen and measured over 200 fixed-seed games, the 66,000-game agent averaged
**55,626** (95% CI [52,207, 59,045]) and reached 2048 in **90.5%** of them. See
[Evaluating Agents](Evaluating-Agents).

---

## Where the code is

| File | What is in it |
|---|---|
| [`training/learner.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/training/learner.py) | The TD(0) loop — the whole algorithm above, in about 190 lines |
| [`training/ntuple.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/training/ntuple.py) | Tuple definitions, symmetries, index tables, the memory map, code generation |
| [`training/reward.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/training/reward.py) | Reward functions and a frank account of their failure modes |
| [`training/trainer.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/training/trainer.py) | The loop around it: statistics, checkpoints, workers |
| [`tests/test_learning.py`](https://github.com/esturisky7-ux/2048-ai/blob/main/tests/test_learning.py) | Proves the generated code matches a naive reference, that the symmetry group is a group, that updates converge without overshoot, and that training measurably improves play |

---

## References

- M. Szubert and W. Jaśkowski, *Temporal Difference Learning of N-Tuple
  Networks for the Game 2048* (IEEE CIG, 2014) — the afterstate TD formulation
  used here.
- K.-H. Yeh, I-C. Wu, C.-H. Hsueh, C.-C. Chang, C.-C. Liang and H. Chiang,
  *Multi-Stage Temporal Difference Learning for 2048-like Games* (2016).
- A. Y. Ng, D. Harada and S. Russell, *Policy Invariance Under Reward
  Transformations* (ICML, 1999) — why the optional shaping terms cannot change
  the optimal policy.
- B. Recht, C. Ré, S. Wright and F. Niu, *Hogwild!: A Lock-Free Approach to
  Parallelizing Stochastic Gradient Descent* (NeurIPS, 2011) — the basis for
  `--workers`.

---

## Related

- [Architecture](Architecture) — how this is implemented efficiently
- [Agents and Strategy Comparison](Agents-and-Strategy-Comparison) — how it compares to search
- [Training Guide](Training-Guide) — running it yourself
