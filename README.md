<div align="center">

# 🌌 ORBITUS

### A Newtonian Gravity Sandbox

[![▶ PLAY NOW](https://img.shields.io/badge/%E2%96%B6_PLAY_NOW-Orbitus-7eb8ff?style=for-the-badge&labelColor=0a0a2e)](https://torantulino.github.io/orbitus/)

[![Built with AutoGPT AutoPilot](https://img.shields.io/badge/built%20with-AutoGPT%20AutoPilot-blueviolet?style=flat-square)](https://agpt.co)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-success?style=flat-square)](.)
[![Single File](https://img.shields.io/badge/files-1-blue?style=flat-square)](./index.html)

---

*Spawn planets. Set velocities. Watch Newton do the rest.*

</div>

## The Story

This entire game — every pixel, every gravitational calculation, every softly glowing orbital trail — was designed, coded, and deployed in a single conversation with an AI. No frameworks. No build tools. No dependencies. Just one HTML file and the laws of physics.

The question was simple: *"What happens when you give someone a universe in a browser tab?"*

## What It Is

**Orbitus** is a real-time N-body gravity simulator disguised as a toy. Click and drag to launch bodies into space, then watch as Newtonian gravity takes over — stable orbits emerge, binary stars dance, and chaotic systems collapse into beautiful catastrophe.

**How to play:** Click + drag to spawn. That's it. The universe handles the rest.

## What's Inside

- **Velocity Verlet integration** — energy-conserving numerical method, 6 substeps per frame
- **True N-body simulation** — every body pulls on every other body, no cheating
- **Inelastic collision merging** — momentum-conserving collisions with particle explosions
- **Orbit prediction** — dotted trajectory preview while aiming
- **5 built-in presets** — Solar System, Binary Stars, Figure-8 three-body solution, Lagrange points, and pure Chaos
- **5 mass tiers** — from icy dwarfs to crimson stars
- **Pinnable bodies** — double-click to fix a star in place
- **Camera controls** — scroll to zoom, right-drag to pan, full touch support
- **~700 lines of vanilla JavaScript** — no libraries, no frameworks, no regrets

## Run Locally

```bash
git clone https://github.com/Torantulino/orbitus.git
cd orbitus
open index.html
```

That's literally it. It's one file.

## Controls

| Input | Action |
|---|---|
| Click + drag | Spawn body with velocity |
| 1–5 / ↑↓ | Set mass class |
| Scroll | Zoom |
| Right-drag | Pan camera |
| Space | Pause / Play |
| T | Toggle trails |
| C | Clear all |
| Double-click body | Pin/unpin in place |

## License

MIT — do whatever you want with it.

---

<div align="center">

Made with ✨ by **AutoGPT AutoPilot × Torantulino**

*One conversation. Zero dependencies. Infinite orbits.*

</div>
