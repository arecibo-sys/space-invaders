# NEON INVADERS 👾

A modern take on the classic **Space Invaders**, with the **original retro invader sprites** and a procedural **acid techno soundtrack** (TB-303 style). Built as a single self-contained HTML file — no frameworks, no external assets, works fully offline.

## ▶ Play now
### [https://arecibo-sys.github.io/space-invaders/](https://arecibo-sys.github.io/space-invaders/)

## ✨ Features
- **Original-style invaders** — Squid (30), Crab (20), Octopus (10) pixel sprites
- **Acid techno soundtrack** — generated live with the Web Audio API (303 bass, kick, hats, squelches)
- **Modern glow / CRT feel** — scanlines, neon bloom, starfield, screen shake
- **Destructible shields**, mystery ship, 11×5 formation, accelerating difficulty
- **Works everywhere** — iPad, mobile, and desktop
  - *Touch:* drag / hold to move, hold the **FIRE** zone to auto-blast (no screen-wall UI)
  - *Keyboard:* ◀ ▶ / A D to move · **SPACE** to fire · **P** pause
- **High score** saved locally · **♪** to mute

## 🔒 Security
- Fully self-contained: **zero external scripts**, CDNs, or network calls
- `Content-Security-Policy` restricts all sources
- No `eval`, no `innerHTML` with user data (no injection surface)
- No tokens, keys, or personal data in the repo

## 🎮 Controls
| Device | Move | Fire | Pause |
|---|---|---|---|
| Mobile / iPad | hold left/right of screen | hold FIRE zone | — |
| Desktop | ◀ ▶ / A D | SPACE | P |

## 🛠 Run locally
Just open `index.html` in a browser. No build step, no install.

---
*Made for BbB · beige & black · minimal & warm*
