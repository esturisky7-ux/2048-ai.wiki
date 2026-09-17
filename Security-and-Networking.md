# Security and Networking

What this project does and does not do on a network, and what to know before
changing any of it.

- [The short version](#the-short-version)
- [No outbound connections](#no-outbound-connections)
- [The one listening socket](#the-one-listening-socket)
- [Exposing the dashboard deliberately](#exposing-the-dashboard-deliberately)
- [Input validation](#input-validation)
- [What the dashboard can and cannot touch](#what-the-dashboard-can-and-cannot-touch)
- [Credentials and private data](#credentials-and-private-data)
- [Code execution](#code-execution)
- [Threat model](#threat-model)
- [Reporting a security issue](#reporting-a-security-issue)

---

## The short version

| | |
|---|---|
| **Outbound network connections** | None, ever |
| **Listening socket** | One: the dashboard, bound to `127.0.0.1` by default |
| **Authentication** | None — which is exactly why the default bind is loopback |
| **Third-party code** | None. Standard library only |
| **Telemetry** | None |
| **Credentials required** | None |
| **CDN / external assets** | None. The dashboard front end loads nothing from the internet |

---

## No outbound connections

The project downloads nothing, uploads nothing and contacts no service. There is
no update check, no telemetry, no crash reporting and no model download.

The dashboard's front end — `index.html`, `app.js`, `style.css` — loads **no
external scripts, fonts or stylesheets**. The charts are drawn on `<canvas>` by
hand-written JavaScript rather than a charting library from a CDN. You can run
the whole project on a machine with no network at all, which is one practical
consequence of the zero-dependency rule.

The only network access you ever need is the one-time `git clone`.

---

## The one listening socket

```bash
python3 server.py
```

binds to **`127.0.0.1:8000`** — the loopback interface. That address is
reachable from your own machine and from nothing else. Other machines on your
network, and the internet, cannot reach it.

**The dashboard has no authentication of any kind.** There is no login, no
token, no password. That is a deliberate design decision for a local
development tool, and it is why the default bind address matters so much: the
security boundary *is* the loopback interface.

---

## Exposing the dashboard deliberately

`--host` changes the bind address:

```bash
python3 server.py --host 0.0.0.0
```

The server prints a warning when the address is not loopback:

```
WARNING: binding to 0.0.0.0, which is not loopback.
         This dashboard has no authentication. Only do this on
         a network you trust.
```

Take it seriously. Anyone who can reach that address can:

- read your training statistics, records and evaluation history;
- see which runs exist on the machine and their sizes;
- ask the server to start playing games, which consumes CPU.

They cannot modify your weights or your checkpoints (see
[below](#what-the-dashboard-can-and-cannot-touch)), but "read-only to a
stranger" is still more than most people intend.

If you genuinely need remote access, the right answer is **not** `--host
0.0.0.0` on an untrusted network. Use an SSH tunnel instead, which gives you
authentication and encryption for free:

```bash
ssh -L 8000:127.0.0.1:8000 you@the-machine
```

Then open <http://127.0.0.1:8000/> on your local machine, with the server still
bound to loopback on the remote one.

---

## Input validation

The dashboard accepts input from the browser, and treats it as untrusted:

| Input | Handling |
|---|---|
| Agent name | Checked against the known list; anything else gets a `400` with `{"error": "unknown agent 'x'"}` |
| Search depth | Clamped to a small range before use |
| Request body | Malformed JSON returns `400`, not a traceback |
| Unknown routes | Return `404` |
| Static file paths | Normalised as POSIX, rejoined with `pathlib`, resolved, and verified to be inside `dashboard/static/` — traversal attempts return `404` |
| Server errors | Returned as JSON with the exception type, not an HTML stack trace |

Responses carry `X-Content-Type-Options: nosniff` and `X-Frame-Options: DENY`.

You can check the traversal defence yourself while the server is running:

```bash
curl -s -o /dev/null -w "%{http_code}\n" "http://127.0.0.1:8000/static/../../train.py"
```

which returns `404`.

---

## What the dashboard can and cannot touch

The dashboard **never talks to the training process**. It reads files the
trainer writes, and for live games it opens the weight file through a
**read-only** memory map.

**It can:**

- read `status.json`, `history.jsonl`, `evaluations.jsonl` and `meta.json`;
- read weight files, read-only, to play its own games;
- spend CPU playing a throttled live game.

**It cannot:**

- write to any checkpoint, weight file or run directory;
- modify, stop or signal a training process;
- corrupt a run in progress, however the browser behaves;
- execute arbitrary code or read files outside `dashboard/static/`.

This is why it is safe to leave the dashboard open during a long training run,
and why watching a game cannot damage an agent.

---

## Credentials and private data

The project needs no credentials, API keys or tokens, and stores none.

`.gitignore` excludes `checkpoints/`, `data/`, `*.f32`, `*.jsonl` and `*.bin`,
and additionally carries patterns for the usual secret filenames — `.env`,
`*.pem`, `*.key`, `id_rsa*`, `*credentials*`, `.netrc` and similar — so that a
key accidentally dropped into the project directory cannot be committed by
reflex.

Two things worth knowing about run data, which is why `data/` is excluded:

- `status.json` records the **process ID** of the trainer;
- evaluation records can contain **absolute paths** from the machine that
  produced them.

Neither is dangerous, but neither belongs in a public repository. If you ever
share run data deliberately, look at it first. See
[Checkpoints and Run Data](Checkpoints-and-Run-Data#why-none-of-this-is-in-git).

---

## Code execution

One thing is worth calling out honestly, because it looks alarming in a code
search: `training/ntuple.py` generates Python source and runs it with `exec`.

That is a performance technique, not an extension point. The generated code is
fully unrolled lookup arithmetic built from the tuple definitions in the module
itself — it never incorporates user input, a config value, a file from disk or
anything from the network. The generated source is kept on the instance as
`.source` so it can be read:

```python
from training.ntuple import NTupleNetwork
print(NTupleNetwork("8x4").source)
```

Config files are parsed with `json.load`, which does not execute anything.
Checkpoints are raw `float32` arrays, not pickles — loading one cannot run code.
This matters if you ever download someone else's checkpoint: a malformed file
can produce a nonsense agent, but not code execution.

---

## Threat model

What this project is designed against, and what it is not:

**Designed for:** a single user running a local development tool on their own
machine. The loopback bind, the read-only weight mapping and the input
validation all exist for that setting.

**Not designed for:** multi-user access, hostile networks, or exposure to the
internet. There is no authentication, no authorisation, no rate limiting, no
TLS and no audit log, and none of those are planned — adding them would mean
adding dependencies and complexity to a tool whose whole point is that it has
neither.

If you need the dashboard somewhere other than your own machine, put it behind
something that does provide those, or use an
[SSH tunnel](#exposing-the-dashboard-deliberately).

---

## Reporting a security issue

This is a small hobby project with no security team and no bounty programme. If
you find something, please
[open an issue](https://github.com/esturisky7-ux/2048-ai/issues) describing it.

Given the threat model above, the things genuinely worth reporting are:

- a way to read or write files outside the project directory through the
  dashboard;
- a way to make the dashboard modify a checkpoint or interfere with training;
- a way to execute code through a config file, a checkpoint or an HTTP request;
- anything that makes outbound network connections.

"The dashboard has no password" is by design, and is documented above.

---

## Related

- [Dashboard Guide](Dashboard-Guide) — what the server does
- [Checkpoints and Run Data](Checkpoints-and-Run-Data) — what is written to disk
- [Architecture](Architecture#the-dashboard) — how the isolation is implemented
- [Installation](Installation) — no install step, nothing outside the project directory
