# Starlink Orbit

Offline browser game with a **Starlink** theme: you pilot a **Starlink satellite** in low Earth orbit, build **laser links**, serve **user terminals** and **gateways**, dodge **debris** and other sats — and try not to get destroyed.

Runs in any modern browser, **no backend**, and **offline** after the first load (PWA).

> **UI language:** the game itself is in **German**. This README is in **English**.

## Play

### Local (file)

Double-click `index.html`, or:

```bash
open index.html
```

### Local server (recommended for PWA / Service Worker)

Service workers and install prompts need `http://` or `https://`:

```bash
cd browser-minigame
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

### GitHub Pages

Enable under **Settings → Pages** (branch `main`, folder `/`):

`https://cookiecr2nk.github.io/browser-minigame/`

## Controls

Mouse/touch and keyboard are **exclusive** — they never fight each other. The mode you use last is the active one.

| Input | Action |
|--------|--------|
| Mouse click/drag or touch | **Pointer mode:** satellite follows the pointer |
| `WASD` / arrow keys | **Keyboard mode:** manual thrust (mouse ignored) |
| `M` | Mute / unmute sound |
| `Space` / `Enter` | Start mission (menu) · skip intro · retry |
| `Esc` | Skip intro |
| 🔊 button | Mute toggle |

## Mission start (cinematic)

Each run begins with a short sequence (skippable):

1. **Starbase** — Starship on the pad  
2. **Liftoff** — ascent from Starbase  
3. **Orbit** — Starship reaches LEO  
4. **Deploy** — Starlink satellite is released  
5. **Solar arrays** — panels unfold  
6. **Return** — Starship reenters toward Starbase  
7. **Landing** — engines-down soft landing on the pad  
8. **Go** — you take control of the satellite in orbit  

## Difficulty

Choose **Leicht / Normal / Schwer** on the start screen (saved in `localStorage`):

| Mode | Effect |
|------|--------|
| **Leicht** | Less debris, slower growth, more power-ups, lower score mult |
| **Normal** | Baseline |
| **Schwer** | More debris & sats, faster objects, steeper difficulty ramp, higher score mult |

High scores are stored **per difficulty**.

## Goal

**Survive as long as possible.** Endless run — pressure ramps up over time (scaled by difficulty).

### Orbit & Earth

- **Earth** is a rotating limb (partial globe: ocean, land, atmosphere).
- **User terminals** and **gateways** are fixed on the surface and rotate with Earth.
- Terminals are common; typically **1–2 gateways** in view at once.
- Other sats fly LEO shells — **ISL laser links** for bonus points.

### Scoring

- Survival time base points  
- **ISL** links to other Starlink sats  
- Downlinks to **user terminals** and **gateways** when you fly over them  
- Multiplier scales with simultaneous links  
- Difficulty score multiplier applied  

### Hazards

| Object | Effect |
|--------|--------|
| Space debris | Collision → game over |
| Other Starlink sats | Too close → game over; in range → ISL + score |

### Power-ups

| Icon | Name | Effect |
|------|------|--------|
| 🛡 | Schild | Absorbs one hit |
| 🧲 | Magnet | Longer link range |
| ⏱ | Zeitlupe | Debris/objects slower |
| ⚡ | Score-Boost | ×2 score briefly |
| 💥 | EMP-Puls | Clears nearby debris |
| 🚀 | Overclock | Higher satellite speed |

Active power-ups show bottom-left with remaining time.

### Orbit events

Random timed events keep long runs interesting (~every 15–30 s):

| Event | Effect |
|-------|--------|
| 🛰 Satelliten-Schwarm | Wave of sats for ISL links |
| ☄️ Schrott-Sturm | More debris, higher score |
| ☀️ Solarflare | Free magnet-like range + tint |
| 🛸 ISS-Überflug | Link the ISS for big bonus (no collision) |
| 💫 Komet | Collect for a score burst |
| 📡 Radio-Blackout | Shorter range, much higher link score |

**Combo** builds while you hold links; breaks after a short gap. Max combo is shown on the game-over screen.

### Starbase

**Starbase is fixed on land** (Texas Gulf / Boca Chica-inspired longitude) with a dedicated coastal land mass. It co-rotates with Earth — it never drifts from land into ocean. During the intro the Earth rotation is frozen with Starbase under the pad; in play you can downlink to Starbase when it is on the limb for extra score.

## Features

- Starship / Starbase deploy intro (Starbase fixed on land)  
- Difficulty levels + per-mode high scores  
- Endless orbit with rising stress  
- Orbit events (swarm, storm, flare, ISS, comet, blackout)  
- Combo system + Starbase downlink  
- ISL links (cyan), terminals (green), gateways (gold)  
- Power-ups (incl. Overclock), toasts, Web Audio SFX  
- Exclusive mouse vs keyboard control  
- PWA: installable, offline cache, fullscreen-capable  
- Responsive + touch + safe-area insets  

## Project layout

```
browser-minigame/
├── index.html              # Game (HTML + CSS + Canvas/JS) — German UI
├── manifest.webmanifest    # PWA manifest (fullscreen)
├── sw.js                   # Service worker (offline cache)
├── icons/                  # App icons (192 / 512, maskable)
├── .nojekyll               # GitHub Pages without Jekyll
└── README.md               # This file (English)
```

No build tools, no npm dependencies — pure frontend.

## Install as PWA

1. Open over **HTTPS** or `localhost`  
2. Browser menu: **Install app** / **Add to Home Screen**  
3. Optional in-game install banner  

Installed builds run fullscreen/standalone and stay playable offline.

## Tech notes

- **Canvas 2D** rendering  
- **Web Audio API** for SFX  
- **Service Worker** + cache  
- **Web App Manifest** (`display: fullscreen`)  
- High scores key: `starlink_orbit_hs_v2` (per difficulty)  
- Difficulty preference: `sl_diff`  

## Disclaimer

Fan minigame inspired by Starlink / SpaceX themes. **Not** affiliated with or endorsed by SpaceX or Starlink.
