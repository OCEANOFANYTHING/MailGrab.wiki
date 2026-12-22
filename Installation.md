# Installation

## Requirements

- Python 3.11 or newer
- Windows, Linux, or macOS
- pip3
- An internet connection (MailGrab pings `oceanofanything.github.io` at startup as a connectivity check — see [FAQ & Troubleshooting](FAQ-and-Troubleshooting) if you're running it somewhere offline/sandboxed)

## Get the code

```shell
git clone https://github.com/OCEANOFANYTHING/MailGrab
cd MailGrab
```

## Install dependencies

**Windows:**

```shell
python install/install.py
```

**Linux / macOS**, into a virtual environment, so you don't need root:

```shell
python3 -m venv .venv
source .venv/bin/activate
python install/install.py
```

Run `source .venv/bin/activate` again whenever you open a new terminal.

The installer runs `pip install -r requirements.txt` and stops with an error if something can't be installed, so you can also run that command yourself. If you add a new import to `MailGrab.py`, add its package to `requirements.txt`.

## Run it

```shell
python MailGrab.py
```

or on Windows, `windows.bat` does the same thing and pauses the console on exit.

Continue to [Quick Start](Quick-Start) for your first crawl.
