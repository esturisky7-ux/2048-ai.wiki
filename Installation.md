# Installation

There is no install step. The project is pure Python standard library: no
`pip`, no virtual environment, no compiler, no NumPy, no GPU driver. Getting it
running means getting **Python 3.10 or newer** and a copy of the files.

- [Requirements](#requirements)
- [Linux](#linux)
- [macOS](#macos)
- [Windows](#windows)
- [Without Git](#installing-without-git)
- [Optional: a virtual environment](#optional-a-virtual-environment)
- [Verifying](#verifying-the-install)
- [Uninstalling](#uninstalling)

---

## Requirements

| | |
|---|---|
| **Python** | 3.10 or newer. Nothing else. |
| **Disk** | ~300 MB for the default network's weight file. Smaller networks are available — see below. |
| **CPU** | Any. More cores help training; a GPU is never used. |
| **RAM** | The default network memory-maps a 268 MB file; 4 GB of RAM is comfortable, 8 GB more so. |
| **Network** | None at run time. The project makes no outbound connections at all. |

If Python or Git are missing, get them from the official sources — do not use
random mirrors:

- **Python** — <https://www.python.org/downloads/>
- **Git** — <https://git-scm.com/downloads>

Git is only needed to *clone* the repository; see
[Installing without Git](#installing-without-git).

### Disk space and network size

The default `4x6` network is the strongest and the largest. If 268 MB is
inconvenient, start a run with a smaller one:

| `--tuple-set` | Weights | File size | Notes |
|---|---|---|---|
| `4x6` | 67.1 M | 268 MB | default; strongest |
| `4x5` | 4.2 M | 17 MB | learns fast early, caps out lower |
| `8x4` | 0.5 M | 2 MB | tiny and quick, clearly weaker at the top end |

On Linux and macOS the file is created *sparse*, so it only occupies what has
actually been written — a fresh 4x6 run typically uses well under 100 MB of
real disk after a few thousand games. On Windows (NTFS) it occupies its full
size immediately.

The network shape can only be chosen when a run is **created**; see
[Training Guide](Training-Guide#choosing-a-network-size).

---

## Linux

Most distributions already ship a suitable Python:

```bash
python3 --version
```

If that prints `3.10` or newer, you are done. Otherwise, on Debian or Ubuntu:

```bash
sudo apt update && sudo apt install python3 git
```

On Fedora: `sudo dnf install python3 git`. On Arch: `sudo pacman -S python git`.

Then:

```bash
git clone https://github.com/esturisky7-ux/2048-ai.git
cd 2048-ai
python3 train.py --check
python3 train.py --games 1000
```

Dashboard, in a second terminal:

```bash
cd 2048-ai
python3 server.py
```

and open <http://127.0.0.1:8000/>.

Linux is the platform the project was developed and hand-tested on, including
multi-hour training runs and a from-scratch clone-and-run.

---

## macOS

macOS ships an old or stub `python3`. Check what you actually have:

```bash
python3 --version
```

If it is below 3.10, or if running it opens the developer-tools prompt, install
a current Python either from the official installer at
<https://www.python.org/downloads/macos/> — the simplest route — or with
[Homebrew](https://brew.sh/):

```bash
brew install python git
```

Then:

```bash
git clone https://github.com/esturisky7-ux/2048-ai.git
cd 2048-ai
python3 train.py --check
python3 train.py --games 1000
```

Dashboard, in a second Terminal tab:

```bash
cd 2048-ai
python3 server.py --open
```

`--open` launches your browser at <http://127.0.0.1:8000/> automatically.

> **macOS note.** Multi-worker training starts workers with `spawn` rather than
> `fork`, because forking is not safe on macOS once system frameworks are
> loaded. The only visible difference is a few seconds of lookup-table building
> per worker at start-up. Single-worker training is identical to Linux. See
> [Platform Support](Platform-Support#multiprocessing).

---

## Windows

1. Install Python from <https://www.python.org/downloads/windows/>. **Tick “Add
   python.exe to PATH”** in the installer — this is the single most common
   source of trouble.
2. Install Git from <https://git-scm.com/downloads> if you want to clone rather
   than download a ZIP.
3. Open **PowerShell** (Start menu → type `powershell`).

Check the install:

```powershell
py --version
```

`py` is the Python launcher that the official installer provides, and it is the
most reliable way to start Python on Windows. If `py` is not found, try
`python`. Note that `python3` generally does **not** work on Windows — typing
it may open the Microsoft Store instead.

Clone and run:

```powershell
git clone https://github.com/esturisky7-ux/2048-ai.git
cd 2048-ai
py train.py --check
py train.py --games 1000
```

Dashboard, in a second PowerShell window:

```powershell
cd 2048-ai
py server.py --open
```

then open <http://127.0.0.1:8000/>.

> **Windows notes.**
> - The weight file is **not** sparse on NTFS, so the default network occupies
>   its full 268 MB from the first run. Use `--tuple-set 4x5` or
>   `--tuple-set 8x4` if that matters.
> - Multi-worker training uses `spawn`; see the macOS note above.
> - **Ctrl-C in the training window stops cleanly and saves**, exactly as on
>   the other platforms.

The complete test suite passes on `windows-latest` in CI on every push; see
[Platform Support](Platform-Support).

---

## Installing without Git

1. Go to <https://github.com/esturisky7-ux/2048-ai>.
2. Click the green **Code** button → **Download ZIP**.
3. Unzip it anywhere you like.
4. Open a terminal in the unzipped folder and continue from
   `python3 train.py --check`.

Everything works identically; you simply cannot `git pull` updates later.

---

## Optional: a virtual environment

You do not need one, because nothing gets installed. If you want the project
isolated anyway:

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1
```

On Debian/Ubuntu, `python3 -m venv` may fail because `ensurepip` is packaged
separately. Either install it (`sudo apt install python3-venv`) or create an
environment without pip, which is all this project needs:

```bash
python3 -m venv --without-pip .venv
source .venv/bin/activate
```

Everything the project writes stays inside the project directory either way —
see [Checkpoints and Run Data](Checkpoints-and-Run-Data).

---

## Verifying the install

```bash
python3 train.py --check
```

checks the engine's merge rules, runs a real 20-game training session in a
temporary directory, writes and discards a checkpoint, and reports which
multiprocessing start method this platform will use. It leaves nothing behind.

```bash
python3 train.py --version
```

prints the project version, the Python version, and the OS and architecture —
the four facts worth having in any bug report.

To run the full test suite (about 70 seconds on a slow laptop):

```bash
python3 -m unittest discover -s tests
```

All 142 tests should pass. See [Contributing](Contributing#running-the-tests)
for what they cover.

---

## Uninstalling

Delete the folder. Nothing was installed anywhere else: no site-packages, no
registry entries, no services, no files outside the project directory.
