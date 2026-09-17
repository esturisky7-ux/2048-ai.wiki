# Quick Start

From nothing to a training agent in about two minutes. If Python is not
installed yet, do [Installation](Installation) first and come back.

> **Which Python command?** `python3` on Linux and macOS, `py` on Windows.
> Every command on this page works with either — just substitute. The
> [Command Reference](Command-Reference#which-python-command) explains why.

---

## 1. Get the code

```bash
git clone https://github.com/esturisky7-ux/2048-ai.git
cd 2048-ai
```

No Git? Use the green **Code ▸ Download ZIP** button on
[the repository page](https://github.com/esturisky7-ux/2048-ai), unzip it, and
`cd` into the folder. Nothing else about this page changes.

## 2. Confirm it works

```bash
python3 train.py --check
```

This plays 20 games with the smallest network in a throwaway directory and
takes about two seconds:

```
2048-ai 1.0.0  (Python 3.12.3 on Linux x86_64, 64-bit)
project root  /home/you/2048-ai
engine        ok  (merge rules, 16 empty cells on a blank board)
training      ok  (20 games, best score 5,552)
checkpoint    ok  (wrote meta.json and weights.f32)
workers       start method 'fork'
```

If any line says anything other than `ok`, go to
[Troubleshooting](Troubleshooting). This output is also the single most useful
thing to paste into a bug report.

## 3. Train your first agent

```bash
python3 train.py --games 1000
```

A thousand games takes roughly a minute on a slow laptop and less on anything
modern. You will see lines like:

```
games       600 |  28.5 g/s  12178 mv/s | a=0.1000 | mean    6,702 med    6,498 best   17,284 | tile 1,024 | 512  65.8% 1k  13.7% 2k   0.0% 4k   0.0%
```

Reading left to right: games played, games and moves per second, learning rate,
mean and median score over the last 1,000 games, best score ever, best tile in
that window, and how often each milestone tile was reached recently.

After 1,000 games the agent already reaches the 512 tile in roughly three
quarters of its games. It is nowhere near done — see
[Training Guide](Training-Guide) for what happens next.

> **Ctrl-C is safe at any moment.** Training finishes the current game, writes
> a checkpoint and exits. Nothing is lost.

## 4. See how good it is

```bash
python3 evaluate.py --games 50
```

This freezes the agent and replays a fixed set of seeded games, so the number
is comparable across runs rather than a moving average. You get a mean score
with a 95% confidence interval and per-tile achievement rates with Wilson
intervals. [Evaluating Agents](Evaluating-Agents) explains what those mean and
why they matter.

## 5. Watch it play

```bash
python3 server.py
```

Open **<http://127.0.0.1:8000/>**, then press **Watch game** in the Live game
panel. The dashboard binds to localhost only and never touches the training
process. Full tour: [Dashboard Guide](Dashboard-Guide).

## 6. Keep training

```bash
python3 train.py --resume
```

Continues from the exact saved game count with the saved configuration. Add
`--workers 2` to use a second CPU core.

---

## The whole thing, copy-pasteable

**Linux / macOS**

```bash
git clone https://github.com/esturisky7-ux/2048-ai.git
cd 2048-ai
python3 train.py --check
python3 train.py --games 1000
python3 evaluate.py --games 50
python3 server.py --open
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/esturisky7-ux/2048-ai.git
cd 2048-ai
py train.py --check
py train.py --games 1000
py evaluate.py --games 50
py server.py --open
```

`--open` launches your browser automatically.

---

## Discovering the rest

Every entry point documents itself:

```bash
python3 train.py --help
python3 evaluate.py --help
python3 server.py --help
python3 experiment.py --help
```

and reports what it is running on:

```bash
python3 train.py --version
```

---

## What just happened on disk

Two directories appeared, both excluded from Git:

```
checkpoints/default/     weights.f32, meta.json, config.json, snapshots/
data/default/            history.jsonl, evaluations.jsonl, status.json
data/tables/             rebuildable lookup-table caches
```

[Checkpoints and Run Data](Checkpoints-and-Run-Data) explains each file, how
resuming works and what is safe to delete.

---

## Where to go next

- **Curious how it learns?** → [How the Learned AI Works](How-the-Learned-AI-Works)
- **Want a strong agent?** → [Training Guide](Training-Guide)
- **Want to compare strategies?** → [Agents and Strategy Comparison](Agents-and-Strategy-Comparison)
- **Want to change something and measure it?** → [Experiments and Configuration](Experiments-and-Configuration)
