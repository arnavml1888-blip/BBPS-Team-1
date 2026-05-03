# BBPS-Team-1
# ⟡ Void Raider

A browser-based 3D space shooter built with Three.js. No installs, no sign-up — just open and play.

![Three.js](https://img.shields.io/badge/Three.js-r128-00F5FF?style=flat-square&logo=threedotjs&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-Single%20File-9D5FFF?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-FF3A5C?style=flat-square)

## Gameplay

Pilot your fighter through a living sector — collect plasma cores drifting through the void, dodge asteroid debris, and survive escalating enemy waves. Hit score milestones to advance your rank, from **Recruit** all the way to **Void Lord**.

The sector shifts on a 30-second cycle between open space (full core density) and nebula storms (scarce cores, aggressive enemies) — forcing you to adapt your strategy on the fly.

## Features

- **Plasma core collection** — intercept 60 drifting cores to charge shields and score points
- **Dynamic sector cycle** — open space vs. nebula storm phases change enemy behavior and core availability
- **7 rank milestones** — Recruit → Pilot → Gunner → Ace → Commander → Admiral → Void Lord
- **Asteroid hazards** — collisions slow your fighter and drain shields
- **3D visuals** — Three.js rendering with point lights, shadow maps, and a procedural starfield

## Controls

| Input | Action |
|---|---|
| `WASD` / Arrow Keys | Maneuver fighter |
| Fly into a core | Collect plasma, gain score |
| Avoid asteroids | Prevent shield drain & slowdown |

## Getting Started

The entire game ships as a single HTML file.

```bash
git clone https://github.com/your-username/void-raider.git
cd void-raider
open spaceshooter.html   # or just double-click it
```

No build step. No dependencies to install. Three.js is loaded from the Cloudflare CDN at runtime.

## Tech Stack

- [Three.js r128](https://threejs.org/) — 3D rendering
- [Orbitron + Rajdhani](https://fonts.google.com/) — typography
- Vanilla JS, HTML5 Canvas — UI, particle effects, day/night cycle animation

## License

MIT
