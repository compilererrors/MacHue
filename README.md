# MacHue

CLI and TUI for local Philips Hue control via Hue Bridge API v2 over HTTPS.

## Overview

This project includes:

- `CLI` for discovery, pairing, light control, scene handling, and config management
- `TUI` (curses) for interactive light and scene control in the terminal
- local config file for bridge IP and API token

Protocol notes:

- Bridge communication uses HTTPS.
- Runtime control uses Hue local API v2 resources (`/clip/v2/resource/...`).
- Pairing (`machue pair`) uses the local whitelist creation flow on `/api`.
- TLS certificate verification is configurable:
  - default: insecure TLS mode (works out of the box with common Hue bridge certificates)
  - strict TLS mode: `--strict-tls` (recommended when certificate trust is configured)

## Technology Choice

The current implementation uses **Python** because it provides:

- fast development and simple distribution in development environments
- built-in support for CLI (`argparse`) and terminal UI (`curses`)
- no external runtime dependencies

For single-binary distribution, **Go** is a natural alternative.

## Requirements

- Python 3.10 or later
- Philips Hue Bridge on the same network

## Install with Homebrew

Homebrew installs Python and both commands. Use `machue --help` for setup or `machue-tui` for the interactive interface.

```sh
brew install compilererrors/tap/machue
```

If Homebrew asks for confirmation, check that it names `compilererrors/tap/machue` before you approve.

## Install from source

```bash
cd <path-to-machue>
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -e .
```

Windows:

```powershell
cd <path-to-machue>
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
py -3 -m pip install -e .
```

## OneDir Install to `~/bin` (macOS/Linux)

Quick install with script:

```bash
./scripts/install_onedir.sh
```

The script prompts for install path with two options:

- `1`: default `~/bin`
- `2`: custom path input

Ensure `~/bin` is in `PATH`:

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Config compatibility note:

- the app still uses `~/.config/machue/config.json`
- existing saved `bridge_ip` / `username` / `strict_tls` continue to work

## Initial Configuration

1. Discover the bridge:

```bash
machue discover
```

2. Create a token using the bridge button (one-time step per new client):

```bash
machue --bridge-ip 192.168.1.10 pair
```

Alternatively, save an existing token:

```bash
machue login --username <TOKEN> --bridge-ip 192.168.1.10
# strict TLS can be saved at the same time
machue --strict-tls login --username <TOKEN> --bridge-ip 192.168.1.10
```

Configuration file:

- path: `~/.config/machue/config.json` (kept consistent across platforms)
- keys: `bridge_ip`, `username`, `strict_tls`

## Usage

Common commands:

```bash
machue list
machue on 1
machue off 1
machue toggle all
machue brightness 1 180
machue groups
machue scenes
machue scenes --group 1
machue scenes --name relax
machue scene <SCENE_ID>
machue config show
machue config set --username <TOKEN>
machue config set --strict-tls
machue --strict-tls list
```

Start the TUI:

```bash
machue tui
# alternatively
machue-tui
```

## Screenshots

### Lights View

![MacHue TUI Lights](assets/images/lights.png)

### Scenes View

![MacHue TUI Scenes](assets/images/scenes.png)

## Testing

Run tests from the repository root:

```bash
python3 -m unittest discover -s tests -v
```

## TUI Keybindings

- `Tab`: switch between `Lights` and `Scenes`
- `1` / `2`: jump directly to `Lights` / `Scenes`
- `←` / `→`: switch views
- `↑/↓` or `j/k`: move selection
- `PgUp` / `PgDn`: move one page
- `g` / `G` or `Home` / `End`: jump to top/bottom
- `Enter` or `Space`: toggle (Lights) / recall (Scenes)
- `+/-`: adjust brightness (Lights)
- `[` / `]`: resize left/right panel proportion
- `0`: reset panel split to default `60/40`
- `l`: switch to Lights
- `s`: switch to Scenes
- `r`: refresh data
- `q` or `Esc`: quit

## Config Commands

- `machue config show`
- `machue config set --bridge-ip 192.168.1.10 --username <TOKEN>`
- `machue config set --strict-tls`
- `machue config set --insecure-tls`
- `machue config clear --username`
- `machue config clear --bridge-ip`
- `machue config clear --strict-tls`
- `machue config clear --all`
- `machue login --username <TOKEN> --bridge-ip 192.168.1.10`

## Troubleshooting

- `Hue error: link button not pressed`: press the bridge button and run `pair` again within the time window.
- `Hue error: Missing bridge IP`: pass `--bridge-ip` or save it with `config set`.
- `Hue error: Missing username/token`: run `pair` or save a token with `login`/`config set`.
- TLS verification failures in strict mode: use `--insecure-tls` or save insecure mode with `machue config set --insecure-tls`.
- `zsh: command not found: python`: use `python3` on macOS/Linux, or `py -3` on Windows.
- `TUI requires curses support` on Windows: reinstall with `py -3 -m pip install -e .` so `windows-curses` is installed.
