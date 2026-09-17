<div align="center">

# 2048 AI

**A laboratory for teaching a computer to play 2048 — and for proving it got better.**

[![tests](https://github.com/esturisky7-ux/2048-ai/actions/workflows/tests.yml/badge.svg)](https://github.com/esturisky7-ux/2048-ai/actions/workflows/tests.yml)
[![python](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/downloads/)
[![platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20macOS%20%7C%20Windows-6f42c1)](Platform-Support)
[![license](https://img.shields.io/badge/license-MIT-green)](https://github.com/esturisky7-ux/2048-ai/blob/main/LICENSE)
[![dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)](Installation)

</div>

![The local dashboard showing a real 66,000-game training run, performance graphs, tile achievement rates, and the learned agent playing 2048](https://raw.githubusercontent.com/esturisky7-ux/2048-ai/main/docs/images/dashboard.png)

<p align="center"><sub>The bundled dashboard, showing real output from the recorded 66,000-game training run.</sub></p>

---

## Start here

| If you want to… | Go to |
|---|---|
| Run your first training session in three commands | **[Quick Start](Quick-Start)** |
| Install on Linux, macOS or Windows | [Installation](Installation) |
| Understand what the AI actually does | [How the Learned AI Works](How-the-Learned-AI-Works) |
| Train seriously, resume, use multiple cores | [Training Guide](Training-Guide) |
| Measure an agent honestly | [Evaluating Agents](Evaluating-Agents) |
| Watch it play | [Dashboard Guide](Dashboard-Guide) |
| Look up a command | [Command Reference](Command-Reference) |
| Fix something | [Troubleshooting](Troubleshooting) |

```bash
git clone https://github.com/esturisky7-ux/2048-ai.git
cd 2048-ai
python3 train.py --games 1000
```

That is the entire installation. There is nothing to `pip install`.

---

## What this is

2048 is a sliding-tile puzzle: every move slides the whole board one way, equal
tiles merge, and the game drops a new tile in a random empty cell. It is easy
to play badly and genuinely hard to play well.

This project contains a fast 2048 simulator, four agents of increasing
strength, a reinforcement-learning trainer that improves by playing against
itself, an evaluation harness that reports confidence intervals, an experiment
framework, and a local web dashboard — all in the Python standard library.

| | |
|---|---|
| **Zero external dependencies** | Python 3.10+ standard library only. No `pip`, no NumPy, no GPU. |
| **Runs everywhere** | Linux, macOS and Windows. See [Platform Support](Platform-Support). |
| **Learns by self-play** | [TD(0) afterstate n-tuple learning](How-the-Learned-AI-Works) — no human strategy is coded in. |
| **Honest measurement** | [Fixed-seed evaluation](Evaluating-Agents) with 95% confidence intervals and Wilson intervals for tile rates. |
| **Live local dashboard** | Charts, records and a game viewer at `http://127.0.0.1:8000/`, [localhost-only by default](Security-and-Networking). |
| **Crash-safe and resumable** | Memory-mapped weights and atomic metadata; Ctrl-C always saves. See [Checkpoints and Run Data](Checkpoints-and-Run-Data). |
| **Tested on all three platforms** | 142 tests, run on Ubuntu, Windows and macOS by CI on every push. |

---

## What it achieves

After **66,000 self-play training games** (about 2.5 hours on a dual-core
Celeron laptop), the learned agent was measured over **200 fixed-seed
evaluation games**:

| Measure | Result |
|---|---|
| Mean score | **55,626** &nbsp;·&nbsp; 95% CI [52,207, 59,045] |
| Median score | 59,012 |
| Reached 2048 | **90.5%** of games &nbsp;·&nbsp; 95% CI [85.6%, 93.8%] |
| Reached 4096 | 57.0% &nbsp;·&nbsp; 95% CI [50.1%, 63.7%] |
| Reached 8192 | 2.5% &nbsp;·&nbsp; 95% CI [1.1%, 5.7%] |
| Best single game | 129,032 |

Those are *evaluation* figures — a frozen agent replaying a fixed set of seeded
games. They are a different kind of number from the live training statistics on
the dashboard, and from the hardware throughput benchmarks. [Performance and
Benchmarks](Performance-and-Benchmarks) explains the difference and gives all
three.

On the **same 100 seeded games**, the four agents compare like this:

| Agent | Mean score | 95% CI | Reached 2048 | Speed |
|---|---|---|---|---|
| [`random`](Agents-and-Strategy-Comparison#random) | 1,025 | [917, 1,133] | 0% | 724 games/s |
| [`heuristic`](Agents-and-Strategy-Comparison#heuristic) | 4,604 | [4,164, 5,044] | 0% | 98 games/s |
| [`expectimax`](Agents-and-Strategy-Comparison#expectimax) | 14,584 | [13,454, 15,714] | 12% | 1.4 games/s |
| [`learned`](Agents-and-Strategy-Comparison#learned) | **54,045** | [49,225, 58,865] | **89%** | 5.5 games/s |

The learned agent scores about 3.7× more than depth-2 expectimax while running
about 3.9× faster. [Why that happens](Agents-and-Strategy-Comparison).

---

## How the pieces fit

```
   train.py ──────► training/ ──────► checkpoints/<run>/weights.f32
      │                 │                        │
      │                 └──► data/<run>/*.jsonl  │
      │                              │           │
 evaluate.py ◄────── agents/ ◄───────┼───────────┘
      │                 │            │
 experiment.py          └──► engine/ │
                                     │
   server.py ────────► dashboard/ ───┘   reads the files, never the trainer
```

[Architecture](Architecture) has the full picture, including why the board is a
single 64-bit integer and how multiple training processes share one weight
table.

---

## Where things live

- **This wiki** — task-oriented guides, deeper explanations, troubleshooting.
- **[README](https://github.com/esturisky7-ux/2048-ai#readme)** — the landing page and a condensed tour.
- **[docs/ARCHITECTURE.md](https://github.com/esturisky7-ux/2048-ai/blob/main/docs/ARCHITECTURE.md)** — the in-repo architecture reference.
- **[docs/COMMANDS.md](https://github.com/esturisky7-ux/2048-ai/blob/main/docs/COMMANDS.md)** — the in-repo command reference.
- **[CONTRIBUTING.md](https://github.com/esturisky7-ux/2048-ai/blob/main/CONTRIBUTING.md)** — how to contribute.

Licensed [MIT](https://github.com/esturisky7-ux/2048-ai/blob/main/LICENSE).
