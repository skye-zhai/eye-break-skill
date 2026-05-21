# Eye Break Skill — Claude Code

A Claude Code skill that creates a **personalized eye-break reminder** for macOS, fully themed around your own cartoon character image.

Upload any cartoon image → Claude analyzes it and generates a beautiful, bespoke full-screen animated overlay — colors, particles, animations, and tagline all derived from your character. No templates, no generic designs.

## What it makes

| Your image | What you get |
|---|---|
| 🐻 White bear surfing | Deep ocean waves, teal timer bar, "Time to catch a wave" |
| 🐻 Tan bear on board | Bright sky blue, coral progress bar, "Ride it easy" |
| 🏕️ Bears by campfire | Dark forest night, fireflies, amber fire glow, "Gather round, rest a while" |
| 🌸 Bears in cherry blossoms | Pink gradient sky, 55 falling petals, "Float where the petals fall" |

The tool tracks **active keyboard/mouse use** (not wall-clock time) via macOS HIDIdleTime — so it only counts down when you're actually at your computer, and resets if you step away.

## Install the skill

1. Find your Claude Code skills directory (usually under `~/Library/Application Support/Claude/.../skills/`)
2. Create a folder called `eye-break` inside it
3. Copy `SKILL.md` into that folder

```
skills/
└── eye-break/
    └── SKILL.md   ← this file
```

4. Restart Claude Code — the skill is now active

## Use it

Just say something like:

> "I want an eye break reminder. Here's my character image: /path/to/my/cat.png — it's a cute astronaut cat."

Claude will:
1. Read your image
2. Design a custom theme (colors, scene, particles, tagline)
3. Generate `eye_break.html`, `eye_break.py`, `install_eye_break.sh`
4. Preview the overlay and offer to install it

## What gets generated

- **`eye_break.html`** — full-screen animated overlay with your character as the hero
- **`eye_break.py`** — background daemon that tracks active use, triggers after 45 min
- **`install_eye_break.sh`** — one-click macOS launchd installer (auto-starts on login)

## Requirements

- macOS (uses IOHIDSystem for idle detection and pywebview for the native overlay)
- Python 3
- `pywebview` — installed automatically by the installer if missing

## Test without installing

```bash
python3 eye_break.py --test
```

Shows the overlay immediately without starting the 45-minute countdown.

---

Made with Claude Code · [Skill by skye-zhai](https://github.com/skye-zhai)
