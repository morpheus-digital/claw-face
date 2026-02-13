# Claw Face — Deployment Guide

Complete installation and deployment instructions for running Claw Face as a kiosk on Linux (GNOME/Wayland) with systemd user services.

## Prerequisites

- Python 3.10+, pip
- pywebview (`pip install pywebview`)
- GNOME/Wayland desktop session
- systemd user services (`loginctl enable-linger $USER` for headless boot)

## 1. Install the Package

```bash
cd ~/Projects/claw-face
pip install -e . --user
```

## 2. Configuration

Create `~/.config/claw-face/config.json`:

```json
{
  "colors": {
    "background": [0, 0, 0],
    "eye_color": [0, 184, 255]
  },
  "behavior": {
    "blink_interval_min": 4.0,
    "blink_interval_max": 8.0,
    "look_interval_min": 3.0,
    "look_interval_max": 7.0,
    "expression_interval_min": 12.0,
    "expression_interval_max": 25.0
  },
  "display": {
    "host": "127.0.0.1",
    "port": 8420,
    "fullscreen": true,
    "window_width": 1024,
    "window_height": 600,
    "fps": 15
  }
}
```

Or generate a default config with `claw-face --save-config` and edit to taste.

## 3. Systemd Services

All service files are in `systemd/`. Copy them all:

```bash
mkdir -p ~/.config/systemd/user
cp systemd/*.service systemd/*.timer ~/.config/systemd/user/
systemctl --user daemon-reload
```

> **⚠️ IMPORTANT:** Service files ship with hardcoded paths (`/home/james/`, `/run/user/1000/`).
> Fix them **before enabling**:
>
> ```bash
> # Replace home directory and UID in all copied service files
> sed -i "s|/home/james|$HOME|g" ~/.config/systemd/user/claw-face-*.service
> sed -i "s|/run/user/1000|/run/user/$(id -u)|g" ~/.config/systemd/user/claw-face-*.service
> systemctl --user daemon-reload
> ```
>
> Affected files: `claw-face-morning.service`, `claw-face-evening.service`, `claw-face-sleepy.service`, `claw-face-tracker.service`

### Service Descriptions

| Service / Timer | Description |
|---|---|
| **claw-face-kiosk.service** | Always-on kiosk mode — runs `claw-face --fps 20` with auto-restart |
| **claw-face-idle.service** | Idle/screensaver mode — launches face after 60s idle, with WebKit memory optimizations |
| **claw-face-tracker.service** | Webcam face tracking — eyes follow detected faces via OpenCV |
| **claw-face-morning.timer/service** | 07:00: wake display (deactivate screensaver + DPMS), restart face, set happy expression |
| **claw-face-sleepy.timer/service** | 21:00: set sleepy expression |
| **claw-face-evening.timer/service** | 22:00: set sleepy expression + blank screen (screensaver + DPMS off) |

## 4. Enable Services

Pick **kiosk** OR **idle** mode (not both):

```bash
# Kiosk (always-on):
systemctl --user enable --now claw-face-kiosk.service

# OR Idle (screensaver):
systemctl --user enable --now claw-face-idle.service
```

Optional — face tracker:

```bash
systemctl --user enable --now claw-face-tracker.service
```

Schedule timers:

```bash
systemctl --user enable --now claw-face-morning.timer
systemctl --user enable --now claw-face-sleepy.timer
systemctl --user enable --now claw-face-evening.timer
```

## 5. OpenClaw Integration (Optional)

Three integration methods are available. Use one or combine them:

### Plugin (Recommended — Automatic Presence)

The plugin in `plugins/claw-face-presence/` drives expressions automatically based on OpenClaw activity:

- **Incoming message** → busy expression + "Incoming" status
- **Agent thinking** → `thinking` expression + "Thinking..." status
- **Tool call** → `focused` expression + "Tool: <name>" status
- **Idle** → resets to configured idle expression + "Ready" status (after 1.5s delay)
- **Error** → `confused` expression + error message (holds for 60s)

```bash
openclaw plugins install -l "$(pwd)/plugins/claw-face-presence"
openclaw plugins enable claw-face-presence
openclaw gateway restart
```

The plugin writes to `~/.config/claw-face/command.json` and `~/.config/claw-face/status.txt`, which the running Claw Face app polls once per second.

### Skill (Explicit Control)

The skill in `skills/openclaw-claw-face/` lets prompts set the face/status directly.
Best used alongside the plugin — the plugin handles automatic presence, the skill gives the agent explicit override control (e.g. heartbeat sleep/wake, special moods).

```bash
# Symlink the skill into OpenClaw's custom skills directory
mkdir -p ~/.openclaw/skills
ln -sfn "$(pwd)/skills/openclaw-claw-face" ~/.openclaw/skills/claw-face-display

# Tell OpenClaw to load skills from that directory
openclaw config set skills.load.extraDirs "[\"$HOME/.openclaw/skills\"]"
openclaw gateway restart
```

> **Note:** The plugin auto-resets to "Ready" when idle. If the agent uses the skill to override the expression, it should reset when done — or simply let the plugin's idle timer handle it.

### Hook (Legacy)

The hook in `hooks/claw-face-auto/` provides limited automatic updates via OpenClaw's internal hook system.

```bash
mkdir -p ~/.openclaw/hooks/claw-face-auto
cp -a hooks/claw-face-auto/* ~/.openclaw/hooks/claw-face-auto/
openclaw hooks enable claw-face-auto
openclaw gateway restart
```

> If using the plugin, disable the hook to avoid conflicts: `openclaw hooks disable claw-face-auto`

## 6. Verify

```bash
systemctl --user status claw-face-kiosk.service
systemctl --user list-timers 'claw-face*'
journalctl --user -u claw-face-kiosk -f
```
