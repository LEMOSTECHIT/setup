# setup

Single script to prepare a wiped Linux notebook with the development stack:
Python, Node, Docker, Hermes Agent, OpenCode, Tailscale, and the server
configuration kit.

## Usage

```bash
curl -fsSL https://raw.githubusercontent.com/LEMOSTECHIT/setup/main/setup_notebook.sh -o setup_notebook.sh && bash setup_notebook.sh
```

With root access to the server:

```bash
curl -fsSL https://raw.githubusercontent.com/LEMOSTECHIT/setup/main/setup_notebook.sh -o setup_notebook.sh && bash setup_notebook.sh --with-ssh
```

## Options

| Option | Effect |
|---|---|
| `--bundle PATH\|URL` | Hermes/OpenCode kit (`.tar.gz`) |
| `--with-ssh` | generates key and enables root on the server |
| `--no-docker` | does not install Docker |
| `--skip-kit` | tools only, without applying configuration |
| `--yes` | asks no questions |

## What it does

1. Detects the system and installs the base tools
2. Python 3.12+ with venv
3. Node.js 22 LTS (with tarball fallback if apt is broken)
4. Docker + Compose (optional)
5. Hermes Agent
6. OpenCode
7. Configuration kit (config, skills, profile, REA)
8. Tailscale and SSH access to the server
9. Validation with a summary

Idempotent: you can run it as many times as you want. Log in `~/setup_notebook.log`.

## Mirror

The same file is also served at `https://lemostech.dev.br/setup`.