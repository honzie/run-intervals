# Interval Run Timer

A lightweight, flat-file HTTPS web app built with standard HTML controls and native Web Audio / Geolocation / SpeechSynthesis APIs. Zero build step, zero frameworks, zero external runtime dependencies.

## Files

- `index.html` — The **complete standalone app** (HTML, CSS, JS, Web Audio synth, inline SVG favicon). You can host just this single file on any HTTPS static host.
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png` — Optional assets if you want mobile users to install it to their Home Screen.

## Features

### MVP
- Configurable warm up (`5:00`), interval (`1:00`), recovery between intervals (`1:00`), reps (`10x`), and cool down (`5:00`).
- Optional recovery after the final interval (off by default).
- Drift-free timer using `Date.now()` timestamps + Screen Wake Lock API (with re-acquire on foregrounding).
- Synthesized Web Audio cues designed to overlap music (e.g. Spotify):
  - **Start:** Drag-race 3-2-1 amber staging pips + high bright dual-tone launch cue.
  - **End:** Simple, unmistakable low brassy horn.
  - **Cool down & finish:** Distinct warm chimes.
- Requests `navigator.audioSession.type = "ambient"` when supported (iOS Safari 17+) to mix over Spotify without pausing playback.
- Settings persist locally in `localStorage`.

### Stretch Goals
- **Meter announcements:** Uses GPS (`Geolocation.watchPosition` + Haversine with accuracy & jump filtering) and `window.speechSynthesis` after the brass horn finishes. Includes a completed interval splits table with pace (`/km`) and CSV copy.
- **Pace variometer:** During active intervals, computes smoothed acceleration (`m/s²`) from GPS speed (or experimental `DeviceMotion` accelerometer) and produces faster, higher beeps when accelerating and slower, lower pulses when decelerating, silent inside a configurable sensitivity deadzone. Includes a **Test Variometer Slider** to tune sensitivity indoors.

## Hosting Behind HTTPS

Because GPS (`Geolocation`), `DeviceMotion`, and Screen Wake Lock require a secure context, serve over `https://` (or `http://localhost` for local testing).

Free flat-file HTTPS hosts:
- **GitHub Pages**
- **Cloudflare Pages**
- **Netlify Drop** (drag and drop the folder or just `index.html`)

Local preview:
```bash
python3 -m http.server 8080
```
Then open `http://localhost:8080` in a browser.

## Runtime Cost & Token Budget

- **Runtime API / LLM token budget:** **0 tokens/month** (100% client-side static HTML/JS).
- **Hosting cost:** **\$0/month** on static HTTPS free tiers.
