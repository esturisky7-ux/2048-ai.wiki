# Dashboard Guide

A local web dashboard for watching training happen, reading the charts, and
watching any agent play a game move by move.

![The dashboard: training status, records with tile achievement bars, performance charts, and the live game viewer](https://raw.githubusercontent.com/esturisky7-ux/2048-ai/main/docs/images/dashboard.png)

- [Starting it](#starting-it)
- [It is localhost-only](#it-is-localhost-only)
- [It cannot disturb training](#it-cannot-disturb-training)
- [Training status](#training-status)
- [Records](#records)
- [Performance charts](#performance-charts)
- [Live game viewer](#live-game-viewer)
- [Deep links](#deep-links)
- [Run selector](#run-selector)
- [The JSON API](#the-json-api)
- [Troubleshooting the dashboard](#troubleshooting-the-dashboard)

---

## Starting it

```bash
python3 server.py
```

Then open **<http://127.0.0.1:8000/>**.

```bash
python3 server.py --open        # start it and open a browser automatically
python3 server.py --port 8080   # if something already uses port 8000
```

Windows: `py server.py --open`.

Stop it with Ctrl-C. You can start it before, during or after training — it
reads whatever is on disk and updates itself every two seconds.

The whole thing is the standard library's `http.server` plus hand-written
HTML/CSS/JS. There is no framework, no build step, no charting library and **no
CDN**: the page loads nothing from the internet.

---

## It is localhost-only

The server binds to `127.0.0.1`, which is reachable from your machine and
nothing else. There is no authentication of any kind, and that default exists
precisely because there is none.

`--host` can change the bind address, and the server prints a warning if you
give it anything that is not loopback. Read
[Security and Networking](Security-and-Networking) before you do.

---

## It cannot disturb training

The dashboard **never talks to the training process**. It reads the run's files
— `status.json`, `history.jsonl`, `evaluations.jsonl`, `meta.json` — and for
live games it opens the weight file through a **read-only** memory map.

So there is no way for watching a game to corrupt a run in progress, and no way
for the dashboard to slow training down meaningfully: the live-game thread stays
only a few dozen moves ahead of what your browser has consumed, and the server
process lowers its own scheduling priority at start-up where the OS supports it.

---

## Training status

The top panel answers *what is happening right now?*

| Field | Meaning |
|---|---|
| **Training status pill** | Whether a trainer is alive for this run. It goes by a heartbeat the trainer writes every 3 seconds plus a check that the process ID still exists; a status older than 15 seconds is reported as stopped rather than as phantom training. |
| **Total games** | The run's lifetime game count — the number that answers "how far along is this?". |
| **Games / sec** | Smoothed games per second, with **moves/sec** underneath. Games/s *falls* as the agent improves because good games are much longer; moves/s is the honest throughput number. |
| **Session** | Duration and game count of the current training session only. |
| **Total train time** | Cumulative training time across every session this run has ever had. |
| **Checkpoint** | How long ago the checkpoint was written, plus the network shape and weight-file size. |
| **Latest evaluation** | The most recent fixed-seed evaluation result — a different kind of number from everything else in this panel. See [Evaluating Agents](Evaluating-Agents#three-kinds-of-number). |

---

## Records

All-time facts about the run, which survive restarts:

- **Best score ever**, and the game number it happened on
- **Highest tile ever**, and the game number it happened on
- **Longest game**, in moves
- **Total games played**, with total moves

Below them, a bar per milestone tile — **512, 1024, 2048, 4096, 8192** — showing
the share of *all* games this run has ever played that reached it, with the
underlying game count.

Because those bars are lifetime figures, they lag the agent's current ability:
a run that has recently got much better still carries all its early weak games
in the denominator. The rolling chart below is the better guide to current
form, and a fixed-seed evaluation is the right way to state it as a number.

---

## Performance charts

Four `<canvas>` charts, drawn by about 200 lines of JavaScript.

### Average score

Rolling mean and median score against games played, with **fixed-seed
evaluation points overlaid**. This is the one chart that shows both kinds of
measurement on the same axis, and the contrast is the point: the rolling lines
are what the agent scored while learning, the evaluation points are what a
frozen copy scored on identical games.

### Highest tile reached

The best tile in each rolling window — a staircase that steps up as the agent
breaks through 1024, 2048, 4096, 8192. Plotted on a log-style scale because
tiles double.

### Tile achievement rate (%)

The share of recent games reaching each milestone, over the whole run. This is
usually the clearest single picture of learning: the 512 line saturates early,
then 1024, then 2048 climbs steadily while 4096 starts to move.

### Games played over time

Cumulative games against elapsed training hours. Its slope *decreasing* is
normal and healthy — it means games are getting longer because play is getting
better.

---

## Live game viewer

Pick an agent and press **Watch game**. A real game is played move by move,
with the board, score, move count, max tile and last direction played.

| Control | Options |
|---|---|
| **Agent** | Learned AI, Expectimax, Heuristic, Random |
| **Search depth** | Shown for Learned and Expectimax. Depth 1 for Learned is the trained policy itself; higher depths search on top of it — stronger, much slower. |
| **Speed** | 0.25×, 0.5×, 1×, 2×, 5×, or Maximum |
| **Stop** | Ends the game and frees the thread |

The status line under the buttons shows the agent, the seed, the current frame
and how many frames are buffered ahead — or `game over — score …, … moves, best
tile …` when it finishes.

Only one live game runs at a time; starting a new one replaces the old.

**Watching `expectimax` at depth 3 next to `learned` at depth 1 is the most
direct way to see the difference** between a search player and a learned one:
the search player thinks visibly, a few moves per second, while the learned
agent plays instantly. [Agents and Strategy
Comparison](Agents-and-Strategy-Comparison) explains why.

---

## Deep links

The viewer can be driven from the URL, which makes a particular game
bookmarkable and reproducible:

```
http://127.0.0.1:8000/?watch=learned&depth=1&speed=5&seed=1
```

| Parameter | Values |
|---|---|
| `watch` | `learned`, `expectimax`, `heuristic`, `random` |
| `depth` | search depth, for `learned` and `expectimax` |
| `speed` | `0.25`, `0.5`, `1`, `2`, `5`, or `0` for maximum |
| `seed` | replays exactly the same game, move for move |
| `run` | which training run's weights to use |

With a `seed`, the game is deterministic: the same URL produces the same game
every time. The screenshot at the top of this page was taken that way.

---

## Run selector

The dropdown in the top right switches between training runs, and the choice is
written into the URL (`?run=NAME`) so it can be bookmarked or shared between
two browser windows.

If the dashboard seems to be showing the wrong numbers — for example "no
training process running" while training is clearly running — check that the
selector is on the run you are training. That is the single most common cause.

---

## The JSON API

Everything the page shows is available as JSON, which is handy for scripting or
for checking that the server is healthy:

| Endpoint | Returns |
|---|---|
| `GET /api/status?run=NAME` | Live status, records, latest evaluation |
| `GET /api/history?run=NAME` | Downsampled history series plus evaluation series |
| `GET /api/runs` | Every run with a checkpoint |
| `GET /api/agents` | Available agent names |
| `GET /api/watch/state?since=N` | Frames of the current live game |
| `POST /api/watch/start` | Start a live game (`agent`, `run`, `depth`, `seed`) |
| `POST /api/watch/stop` | Stop it |

```bash
curl -s "http://127.0.0.1:8000/api/status?run=default"
```

Inputs are validated: unknown agent names are rejected with a 400, search depth
is clamped, malformed JSON gets a 400 rather than a traceback, and static file
serving is confined to `dashboard/static/` with path traversal rejected.

---

## Troubleshooting the dashboard

**`Address already in use`.** Something else has port 8000 — use
`python3 server.py --port 8080`.

**"No training process running" while training.** Almost always the run
selector pointing at a different run. Otherwise the trainer may have died;
check its terminal.

**The charts are empty.** No history yet. History rows are written every
`--report-every` games (200 by default), so train a few hundred games first.

**"Watch game" says there are no weights.** That run has not been trained yet.
Train it, or switch runs, or watch `heuristic`/`random`, which need no weights.

More in [Troubleshooting](Troubleshooting).

---

## Related

- [Training Guide](Training-Guide) — producing the data the dashboard shows
- [Security and Networking](Security-and-Networking) — what listening on a port means here
- [Checkpoints and Run Data](Checkpoints-and-Run-Data) — the files it reads
- [Command Reference](Command-Reference#the-dashboard) — every flag
