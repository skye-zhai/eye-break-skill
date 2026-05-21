---
name: eye-break
description: >
  Creates a personalized eye-break reminder tool for macOS. The user uploads a cartoon/character image
  and Claude generates a beautiful, bespoke full-screen animated overlay page themed around that character,
  plus a Python launcher that tracks real active keyboard/mouse use and shows the overlay every 45 minutes.
  
  Trigger this skill whenever the user mentions: eye break, eye care reminder, screen break, taking breaks
  from the computer, 45-minute rule, eye protection tool, break reminder, or uploads a cartoon image
  and wants a break tool. Also trigger if they want to install something that reminds them to rest their eyes.
  
  Even if they just say "make me an eye break thing" or "I want a break reminder with my character" —
  this skill handles the full end-to-end flow.
---

# Eye Break Reminder — Personalized macOS Tool

This skill creates a complete eye-protection reminder tool, fully themed around the user's own character image. The result feels like a real product — not a template — with animations, color palette, and mood all derived from the uploaded image.

## What gets created

1. **`eye_break.html`** — full-screen animated overlay (the star of the show)
2. **`eye_break.py`** — Python launcher that tracks active use via macOS HIDIdleTime
3. **`install_eye_break.sh`** — one-click installer that registers a launchd service

---

## Step 1: Get the image

There are three ways the user can provide the image — handle each one:

**A) Image already in the conversation** (best UX — they dragged it in or attached it)
Read the attached image directly. No path needed. Save it to a working directory (e.g. `~/Desktop/eye-break-[character]/`) so you can reference it in the HTML and installer.
```bash
mkdir -p ~/Desktop/eye-break-preview
cp <attached-file-path> ~/Desktop/eye-break-preview/<filename>
```

**B) URL** (they paste a link from the web, WeChat, social media, etc.)
Fetch the image with WebFetch, save it locally, then use that local path.
```bash
curl -L "https://..." -o ~/Desktop/eye-break-preview/character.jpg
```
Then use `~/Desktop/eye-break-preview/character.jpg` as the image path throughout.

**C) Local file path** (they type or paste a path like `/Users/alice/Downloads/cat.png`)
Use the path directly — no copying needed unless you want to bundle it.

---

**If no image yet**, ask for one with minimal friction — and make it concrete:
> "To get started, just tell me your image path, like:
> `/Users/yourname/Desktop/cat.jpg`
> 
> On macOS: find your image in Finder → hold Option + right-click → 'Copy … as Pathname'
> Or paste a URL if it's online."

Don't ask about character type or vibe upfront — read the image first, then derive the theme yourself in Step 2. Only ask if something is genuinely ambiguous after you've seen it.

---

## Step 2: Analyze the image and design the theme

Read the image file and look at it carefully. Derive:

**Color palette** — extract 3–5 dominant colors from the image. Note the primary hue (warm/cool), the saturation level, any accent colors.

**Character personality** — what is the character doing or feeling? What environment suits them? Some examples:
- A surfing bear → ocean/waves, aqua and deep blue tones, loose and breezy
- A space cat → cosmic/nebula, deep purple and star-gold, dreamy
- A forest fox → woodland, amber and deep green, grounded
- A campfire scene → deep forest night, amber fire glow, cozy and warm
- A cherry blossom scene → soft pink and lavender, falling petals, dreamy romantic

**Background concept** — imagine a scene where this character is at rest, thriving, happy. That becomes the background world.

**Tagline** — write a short, poetic 5–7 word headline for the break screen that fits the character's vibe.
- Ocean bear → "Time to catch a wave"
- Space cat → "Drifting through the quiet cosmos"
- Forest fox → "Step into the golden hour"
- Campfire bears → "Gather round, rest a while"
- Cherry blossom → "Float where the petals fall"

Write out your theme decisions before coding. This thinking directly shapes the output quality.

---

## Step 3: Generate `eye_break.html`

Generate a single self-contained HTML file. The design must feel **original and bespoke** — every color, animation, and detail should derive from Step 2, not be generic defaults.

### Structure (always follow this)

```
Full-screen layered background (fixed, z-index 0–3)
  → Sky/space/forest/etc gradient derived from character palette
  → Atmospheric layer (sun glow, stars, canopy, fire glow, etc) z-index 1
  → Light effects (rays, sparkles, dappled light) z-index 2
  → Ambient particles (bubbles, dust, fireflies, petals, snowflakes) z-index 3

Upper content area (relative z-index 10)
  → Title (the tagline, font-weight 300, large tracking)
  → Subtitle (1 line, small, muted — e.g. "Look far away · let your eyes breathe")
  → Breathing hint (pulsing softly)
  → Timer block:
       Large thin number (font-weight 100, ~80px)
       2px progress bar below it (gradient, glows slightly)
       Tiny uppercase label "EYE BREAK" below the bar

Environment section (position: fixed; bottom: 0; ~40–45vh tall)
  → The character's world: waves, space floor, forest floor, water surface, etc
  → 3 animated SVG layers at different speeds and opacities
  → Deep base gradient matching the scene

Character (position: fixed; centered; bottom ~27%)
  → <img> in a circle with radial-gradient mask fade at edges
     -webkit-mask-image: radial-gradient(circle, black 62%, rgba(0,0,0,0.5) 76%, transparent 88%)
  → Floating animation that matches the scene
  → Optional: a glow or shadow below

Skip button (position: fixed; bottom: 32px; centered)
  → Frosted glass pill: rgba(255,255,255,0.12), blur, rounded-full
  → Hover: slight scale-up, brighter

Done overlay (position: fixed; inset: 0; z-index 50)
  → Semi-transparent fog appears when timer ends
  → Celebratory message bounces in
```

### Close mechanism (critical — use exactly this pattern)

The window is a pywebview native overlay. The only reliable close mechanism is a local HTTP server. Use this JS:

```javascript
const closePort = new URLSearchParams(location.search).get('p');

function closeWindow() {
  if (closePort) {
    fetch('http://127.0.0.1:' + closePort + '/close').catch(() => {});
  }
  setTimeout(() => window.close(), 400);
}
function skipBreak() { closeWindow(); }
```

Block Escape key:
```javascript
document.addEventListener('keydown', e => { if (e.key==='Escape') e.preventDefault(); });
```

### Image reference

Use the exact path the user gave:
```html
<img class="surfer-img" src="/Users/alice/Downloads/cat.png" alt="character" />
```

### Timer logic

```javascript
const BREAK_SECONDS = 5 * 60;
let startTs = Date.now();
let finished = false;

function fmt(s) {
  return `${Math.floor(s/60)}:${String(s%60).padStart(2,'0')}`;
}

function tick() {
  if (finished) return;
  const elapsed = Math.floor((Date.now() - startTs) / 1000);
  const rem = Math.max(0, BREAK_SECONDS - elapsed);
  document.getElementById('timerBar').style.width = (rem / BREAK_SECONDS * 100) + '%';
  document.getElementById('timerNum').textContent = fmt(rem);
  if (rem <= 0) { finished = true; showDone(); return; }
  setTimeout(tick, 500);
}

function showDone() {
  document.getElementById('doneOverlay').classList.add('active');
  setTimeout(closeWindow, 3000);
}

tick();
```

### Quality checklist before finalizing HTML

- [ ] Colors derived from the image, not generic blues/grays
- [ ] Tagline matches the character's world
- [ ] Character has a floating animation that fits the scene (surf bob, zero-gravity drift, campfire sway, petal float)
- [ ] SVG/canvas environment layers have 3 different speeds creating depth parallax
- [ ] Timer is minimal (thin number + 2px bar), not bulky or circular
- [ ] Skip button is frosted-glass pill, not a default browser button
- [ ] Done overlay has a message that fits the character vibe
- [ ] No placeholder text, no "TODO"

---

## Step 4: Generate `eye_break.py`

```python
#!/usr/bin/env python3
"""
Eye Break Reminder
Tracks *active* computer use via macOS HIDIdleTime.
Only counts time when you're actually at the keyboard/mouse.
Steps away (idle > 5 min) pause and reset the 45-minute timer.
"""

import time
import sys
import os
import subprocess
import textwrap

INTERVAL_MINUTES  = 45
BREAK_DURATION    = 300
IDLE_RESET_MINS   = 5
CHECK_INTERVAL    = 30

IDLE_RESET_SECS = IDLE_RESET_MINS * 60
TARGET_SECS     = INTERVAL_MINUTES * 60

SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))
HTML_FILE  = os.path.join(SCRIPT_DIR, "eye_break.html")


def get_idle_seconds() -> float:
    try:
        out = subprocess.check_output(
            ["ioreg", "-c", "IOHIDSystem"], stderr=subprocess.DEVNULL
        ).decode()
        for line in out.splitlines():
            if "HIDIdleTime" in line:
                ns = int(line.strip().split()[-1])
                return ns / 1_000_000_000
    except Exception:
        pass
    return 0.0


def show_break_window():
    html_url = f"file://{HTML_FILE}"
    code = textwrap.dedent(f"""
        import webview, os, threading, time, http.server, socket

        BREAK_DURATION = {BREAK_DURATION}
        HTML_URL = {repr(html_url)}

        with socket.socket() as _s:
            _s.bind(('', 0))
            port = _s.getsockname()[1]

        class _Handler(http.server.BaseHTTPRequestHandler):
            def do_GET(self):
                self.send_response(200)
                self.send_header('Access-Control-Allow-Origin', '*')
                self.end_headers()
                self.wfile.write(b'ok')
                threading.Timer(0.15, lambda: os._exit(0)).start()
            def log_message(self, *a): pass

        threading.Thread(
            target=http.server.HTTPServer(('127.0.0.1', port), _Handler).serve_forever,
            daemon=True
        ).start()

        threading.Thread(
            target=lambda: (time.sleep(BREAK_DURATION + 15), os._exit(0)),
            daemon=True
        ).start()

        win = webview.create_window(
            "Eye Break",
            HTML_URL + f"?p={{port}}",
            fullscreen=True, on_top=True, easy_drag=False,
        )
        webview.start()
    """)
    subprocess.run([sys.executable, "-c", code])


def fmt_secs(s: int) -> str:
    return f"{s // 60}m {s % 60:02d}s"


def countdown_loop():
    print(f"👁  Eye Break — triggers after {INTERVAL_MINUTES} min of *active* use.")
    print(f"   Resets automatically if you're away for >{IDLE_RESET_MINS} min.")
    print("   Ctrl+C to stop.\n")

    active_secs = 0
    was_idle    = True

    while True:
        time.sleep(CHECK_INTERVAL)
        idle = get_idle_seconds()

        if idle >= IDLE_RESET_SECS:
            if not was_idle:
                print(f"💤  Away — timer paused & reset (had {fmt_secs(active_secs)} active)")
                active_secs = 0
                was_idle = True
        else:
            if was_idle:
                print(f"👋  Active — starting {INTERVAL_MINUTES}-min eye-break timer")
                was_idle = False
            active_secs += CHECK_INTERVAL
            if active_secs % (5 * 60) < CHECK_INTERVAL:
                remaining = TARGET_SECS - active_secs
                print(f"⏱   {fmt_secs(active_secs)} active — {fmt_secs(max(0, remaining))} until break")
            if active_secs >= TARGET_SECS:
                print("🏄  Break time!")
                active_secs = 0
                was_idle    = True
                show_break_window()
                print("✅  Break done — timer reset.\n")


if __name__ == "__main__":
    if not os.path.exists(HTML_FILE):
        print(f"❌  Cannot find eye_break.html in {SCRIPT_DIR}")
        sys.exit(1)
    if "--test" in sys.argv:
        print("🧪  Test mode — showing overlay now...")
        show_break_window()
        sys.exit(0)
    try:
        countdown_loop()
    except KeyboardInterrupt:
        print("\n👋  Eye Break stopped.")
```

---

## Step 5: Generate `install_eye_break.sh`

Replace `CHARACTER_IMAGE` with the actual image filename (e.g. `cat.png`).

```bash
#!/bin/bash
set -e

INSTALL_DIR="$HOME/.eye_break"
PLIST_PATH="$HOME/Library/LaunchAgents/com.user.eyebreak.plist"
LABEL="com.user.eyebreak"
SRC_DIR="$(cd "$(dirname "$0")" && pwd)"

echo "👁  Eye Break Reminder — installing..."
mkdir -p "$INSTALL_DIR"

IMAGE_FILE="CHARACTER_IMAGE"
# Search for image alongside script or one level up
IMAGE_SRC_PATH="$SRC_DIR/$IMAGE_FILE"
[ ! -f "$IMAGE_SRC_PATH" ] && IMAGE_SRC_PATH="$(dirname "$SRC_DIR")/$IMAGE_FILE"

for f in eye_break.py eye_break.html; do
  [ ! -f "$SRC_DIR/$f" ] && echo "❌ Missing $f" && exit 1
done
[ ! -f "$IMAGE_SRC_PATH" ] && echo "❌ Cannot find $IMAGE_FILE" && exit 1

cp "$SRC_DIR/eye_break.py"   "$INSTALL_DIR/eye_break.py"
cp "$SRC_DIR/eye_break.html" "$INSTALL_DIR/eye_break.html"
cp "$IMAGE_SRC_PATH"          "$INSTALL_DIR/$IMAGE_FILE"

# Patch image path in installed HTML
sed -i '' "s|src=\"[^\"]*$IMAGE_FILE\"|src=\"./$IMAGE_FILE\"|g" "$INSTALL_DIR/eye_break.html"
echo "✅ Assets installed to $INSTALL_DIR"

PYTHON_PATH=$(which python3)
[ -z "$PYTHON_PATH" ] && echo "❌ python3 not found" && exit 1

# Check pywebview
python3 -c "import webview" 2>/dev/null || pip3 install pywebview --break-system-packages

cat > "$PLIST_PATH" <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>        <string>${LABEL}</string>
  <key>ProgramArguments</key>
  <array>
    <string>${PYTHON_PATH}</string>
    <string>${INSTALL_DIR}/eye_break.py</string>
  </array>
  <key>RunAtLoad</key>    <true/>
  <key>KeepAlive</key>    <true/>
  <key>StandardOutPath</key>  <string>${INSTALL_DIR}/eye_break.log</string>
  <key>StandardErrorPath</key><string>${INSTALL_DIR}/eye_break_error.log</string>
</dict>
</plist>
EOF

launchctl unload "$PLIST_PATH" 2>/dev/null || true
launchctl load "$PLIST_PATH"
echo "✅ Service running — eye break every 45 min of active use"
echo ""
echo "To test now:  python3 $INSTALL_DIR/eye_break.py --test"
echo "To uninstall: launchctl unload $PLIST_PATH && rm $PLIST_PATH"
```

---

## Step 6: Save files and offer to install

Save all three files to a folder (suggest next to the user's image).

**Prerequisite check:**
```bash
python3 -c "import webview; print('ok')"
# If fails: pip3 install pywebview --break-system-packages
```

**Test the overlay directly** (doesn't install anything):
```bash
python3 eye_break.py --test
```

**Install** (only if user wants it):
```bash
bash install_eye_break.sh
```

---

## Design philosophy

The goal is output that feels designed specifically for this character — not a template with a different color swapped in. Before coding, ask:

- Does the background world make sense for this character?
- Do the particles fit? (Stars for space, petals for cherry blossom, embers for campfire, bubbles for ocean)
- Is the animation speed right? (Slow drift for lazy/dreamy, faster bob for energetic)
- Does the tagline feel written for this character?
- Does the text color work against this background? (Dark backgrounds → white text; very light backgrounds → deep tinted text)

The best output feels like: *"Oh wow, this was made for my character."*
