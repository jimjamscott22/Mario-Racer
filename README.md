# Desk Racer

A 3D micro-scale desktop roller-coaster kart racing game built with **Three.js**, **Rapier3D** physics, and a procedural **Web Audio** engine synthesizer. Race a 1:150 micro-kart across a banked neon-lit circuit weaving around a mechanical keyboard, mouse, monitor, studio lamp, books, and desktop figurines.

## Highlights

- **3D Banked Coaster Circuit**: Smooth spline-driven track with banked corkscrews, elevation drops, under-track RGB LEDs, and golden-hour / night studio atmosphere.
- **Rapier3D Vehicle Physics**: Responsive steering, braking, rail impacts with subtle camera feedback, and a 3-lap time trial with Formula 1 countdown and autopilot mode.
- **4 Camera Views + Live Zoom**:
  - **Chase View (`1`)** — Zoomed-out trailing view for clear visibility of upcoming corners and track edges.
  - **Cockpit (`2`)** — Low-slung pure-road POV.
  - **Full Desk View (`3`)** — Free interactive orbit around the entire desktop diorama.
  - **Drone View (`4`)** — Pulled-back elevated aerial tracking camera.
  - **Live Zoom (`Scroll` / `+` / `-` / `0`)** — Smoothly fine-tune camera zoom on the fly in Chase and Drone views (saved automatically in your browser).
- **Procedural Web Audio Synth**: Dynamic engine pitch, tire/drift cues, and rail impact audio generated directly via the Web Audio API.
- **Custom Post-Processing**: Hardware-depth Bokeh depth-of-field autofocus, Unreal Bloom for neon LED accents, ACES Filmic tone mapping, and FXAA.

## Controls

| Input | Action |
| --- | --- |
| `W` / `Up` | Accelerate |
| `A` / `D` or `Left` / `Right` | Steer |
| `S` / `Down` | Brake / Reverse |
| `1` – `4` | Switch camera view (Chase, Cockpit, Full Desk, Drone) |
| `Mouse Wheel` or `+` / `-` | Live zoom in / out (Chase & Drone views) |
| `0` | Reset live zoom to default (`100%`) |
| `Enter` | Start 3-lap time trial / Race again |
| `P` | Toggle coaster autopilot |
| `R` | Reset race |
| `M` | Mute / unmute sound |

## Tech Stack

- **3D Rendering**: Three.js (`WebGLRenderer`, `EffectComposer`, custom `BokehPass`, `UnrealBloomPass`, `OrbitControls`)
- **Physics**: `@dimforge/rapier3d-compat`
- **Audio**: Procedural Web Audio API synthesizer
- **Build Tool**: Vite + TypeScript

## Local Setup & Running

### Prerequisites

- **Node.js** 18 or higher
- **npm** 9 or higher

### Installation

```bash
# 1. Install dependencies
npm install

# 2. Start the development server (runs on http://localhost:3000)
npm run dev
```

### Production Build & Preview

```bash
# Build for production (fetches static 3D GLB assets into dist/)
npm run build

# Preview the production bundle locally on http://localhost:3000
npm run preview
```

### Type-Check / Lint

```bash
npm run lint
```
