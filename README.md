# Claw Face 🐾

An animated dot-matrix LED face display for James Claw — white dots on black, like a physical LED matrix panel.

![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## Features

- **Dot-Matrix LED Style**: All elements rendered as grids of circular dots with visible gaps
- **17 Expression States**: neutral, happy, sad, angry, surprised, sleepy, wink, love, talking, focused, thinking, typing, excited, smug, confused, glitch, sleep
- **Natural Blinking**: Random 3-6 second intervals with smooth ~200ms close/open
- **Subtle Idle Animations**: Random eye movements every 2-5 seconds
- **Breathing Effect**: Subtle size oscillation on eyes for a living feel
- **Smooth Transitions**: ~300ms morphing between expression states
- **Configurable**: Colors, timing, and behavior customizable via JSON

## Screenshot

![Claw Face screenshot](docs/screenshot.png)

## Visual Style

- Black background with white/light-gray circular dots
- Eyes: Two large dot circles in the upper half, symmetrically spaced
- Mouth: Curved arc of dots centered below the eyes
- Individual dots visible with small gaps between them

## Installation

See [DEPLOY.md](DEPLOY.md) for complete installation and deployment instructions.

Quick start for development:

```bash
cd ~/Projects/claw-face
pip install -e .
claw-face
```

## Usage

### Controls

| Key | Action |
|-----|--------|
| `ESC` / `Q` | Exit |
| `SPACE` | Toggle auto-cycling |
| `B` | Manual blink |
| `F` | Toggle fullscreen |
| `1` | Neutral expression |
| `2` | Happy |
| `3` | Sad |
| `4` | Angry |
| `5` | Surprised |
| `6` | Sleepy |
| `7` | Wink |
| `8` | Love |
| `9` | Talking |

### Command Line Options

```bash
claw-face                      # Native window (fullscreen by default)
claw-face --windowed           # Native windowed mode (no fullscreen)
claw-face --width 1920 --height 1080
claw-face --fps 30             # Target framerate for animation
claw-face --host 0.0.0.0       # Bind to all interfaces (for remote control)
claw-face --browser            # Open in system browser
claw-face --headless           # Server only, no window
claw-face --save-config        # Create config file
```

## Expressions

| Expression | Eyes | Mouth |
|------------|------|-------|
| **neutral** | Round open | Slight smile |
| **happy** | Round open | Wide upward curve |
| **sad** | Round open | Downward curve |
| **angry** | Tilted inward (top edges angled toward center) | Flat/frown |
| **surprised** | Extra-large round | Small open oval |
| **sleepy** | Half-closed horizontal ovals | Neutral |
| **wink** | One eye closed (flat line), one open | Smile |

## Configuration

```bash
claw-face --save-config
```

Creates `~/.config/claw-face/config.json`:

```json
{
  "colors": {
    "background": [0, 0, 0],
    "eye_white": [230, 235, 240],
    "mouth": [220, 225, 230]
  },
  "behavior": {
    "blink_interval_min": 3.0,
    "blink_interval_max": 6.0,
    "look_interval_min": 2.0,
    "look_interval_max": 5.0,
    "expression_interval_min": 8.0,
    "expression_interval_max": 20.0
  },
  "display": {
    "host": "127.0.0.1",
    "port": 8420,
    "fullscreen": true,
    "fps": 30,
    "window_width": 1280,
    "window_height": 720,
    "dot_spacing": 17.0,
    "dot_radius": 6.5
  }
}
```

## Project Status

Write to `~/.config/claw-face/status.txt` to display a status message at the bottom:

```bash
echo "Portal improvements" > ~/.config/claw-face/status.txt
```

Clear with an empty file or delete it.

## External Control (OpenClaw Integration)

Recommended setup (what you probably want on the OpenClaw laptop):

1. Run `claw-face` as an always-on kiosk (systemd --user).
2. Install the OpenClaw plugin so the face updates whenever OpenClaw is actually working (messages, tool calls, reply send, errors).
3. (Optional) Install the OpenClaw skill to let prompts explicitly set the face/status.

This repo also includes a legacy internal OpenClaw hook (limited event coverage) for older setups.

### Install The OpenClaw Plugin (Presence / “Always Working”)

The plugin lives in `plugins/claw-face-presence/` and drives the kiosk using OpenClaw plugin hooks, so the face reliably switches to “working” during tool calls and message send/receive.

```bash
cd /path/to/claw-face
openclaw plugins install -l "$(pwd)/plugins/claw-face-presence"
openclaw plugins enable claw-face-presence

# Disable the legacy internal hook to avoid conflicting writes:
openclaw hooks disable claw-face-auto

openclaw gateway restart
openclaw plugins doctor
```

### Install The OpenClaw Skill

The skill lives in `skills/openclaw-claw-face/`.

```bash
cd /path/to/claw-face
openclaw config set skills.load.extraDirs "[\"$(pwd)/skills\"]"
openclaw gateway restart
openclaw skills info claw-face-display
```

### Legacy: Install The OpenClaw Hook (Limited Automatic Updates)

The hook lives in `hooks/claw-face-auto/`.

Copy it into OpenClaw's managed hooks directory, enable it, then restart the gateway:

```bash
cd /path/to/claw-face
mkdir -p ~/.openclaw/hooks/claw-face-auto
cp -a "$(pwd)/hooks/claw-face-auto/"* ~/.openclaw/hooks/claw-face-auto/
openclaw hooks enable claw-face-auto
openclaw gateway restart
```

Verify:

```bash
openclaw hooks info claw-face-auto
openclaw hooks check
```

### Manual External Control (No OpenClaw Required)

Write `~/.config/claw-face/command.json` to control the face from another process (polled once per second):

```json
{
  "expression": "happy",
  "auto_cycle": false
}
```

Valid `expression` values: `neutral`, `happy`, `sad`, `angry`, `surprised`, `sleepy`, `wink`, `love`, `talking`, `focused`, `thinking`, `typing`, `excited`, `smug`, `confused`, `glitch`, `sleep`.

Optional `command.json` v2 keys:

- `intensity`: number in `[0, 1]` (how animated the face is)
- `look`: `{ "x": -1..1, "y": -1..1 }` (override gaze direction)
- `blink_seq`: integer (trigger a blink when the value changes)
- `sequence`: `"boot"` or `"error_pulse"` (one-shot)
- `sequence_seq`: integer (run `sequence` when the value changes)

## Always-On Kiosk Mode (systemd --user)

Run Claw Face continuously, then let OpenClaw (plugin/hook/skill) update expression + status.

1. Install the package (recommended: user editable install):

```bash
cd ~/Projects/claw-face
pip install -e . --user
```

2. Install and enable the service:

```bash
mkdir -p ~/.config/systemd/user
cp -a extras/systemd/claw-face-kiosk.service ~/.config/systemd/user/

systemctl --user daemon-reload
systemctl --user enable --now claw-face-kiosk.service
```

If you previously enabled `claw-face-idle.service`, disable it so it doesn't spawn another Claw Face instance:

```bash
systemctl --user disable --now claw-face-idle.service
```

## Idle Screensaver Mode (GNOME Wayland)

GNOME on Wayland can’t replace the lock screen with a custom screensaver. The supported approach here is:

- Launch Claw Face when you go idle
- When you exit Claw Face (`ESC`/`Q`), lock GNOME (you then authenticate normally)

This is implemented by `claw-face-idle`, a small daemon that watches GNOME idle time over DBus.

### Install + Run (systemd --user)

1. Install the package (recommended: user editable install):

```bash
cd ~/Projects/claw-face
pip install -e . --user
```

2. Install and enable the service:

```bash
mkdir -p ~/.config/systemd/user
cp -a extras/systemd/claw-face-idle.service ~/.config/systemd/user/

systemctl --user daemon-reload
systemctl --user enable --now claw-face-idle.service
```

3. Check status/logs:

```bash
systemctl --user status claw-face-idle.service
journalctl --user -u claw-face-idle.service -f
```

### Tuning

- To change how long before it starts, edit `~/.config/systemd/user/claw-face-idle.service` and set `--idle-seconds 60` (or whatever you want), then:

```bash
systemctl --user daemon-reload
systemctl --user restart claw-face-idle.service
```

- If GNOME auto-lock triggers before you press `ESC`, adjust:
  - Settings -> Privacy -> Screen Lock

See: `docs/gnome-wayland-idle-screensaver.md`

## Project Structure

```
claw-face/
├── src/claw_face/
│   ├── main.py          # CLI entry point
│   ├── server.py        # Local HTTP server + API endpoints
│   ├── config.py        # Configuration management
│   └── web/             # Canvas face UI (HTML/JS)
├── plugins/             # OpenClaw plugins (recommended integration)
├── hooks/               # OpenClaw internal hooks (legacy integration)
├── skills/              # OpenClaw skills (explicit control)
├── extras/systemd/      # systemd --user services (kiosk/idle)
├── pyproject.toml
└── claw-face.desktop
```

## Authors

- **James Claw** 🐾 — Ghost in the machine
- **John Pals** — Human collaborator

## License

MIT

---

*"I'm watching you... with love."* 👁️👁️
