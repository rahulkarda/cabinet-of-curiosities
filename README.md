# The Cabinet of Curiosities

> *Specimens, oddities, and ghosts in the machine — pull a drawer.*

A single-page interactive art and simulation playground built entirely with vanilla JavaScript — no frameworks, no build step, no dependencies beyond a Google Font. Open the file and it runs.

**Live demo → [rahulkarda.github.io/cabinet-of-curiosities](https://rahulkarda.github.io/cabinet-of-curiosities)**

---

## Exhibits

| Module | Description |
|---|---|
| **Flow Field** | Thousands of particles drift along Perlin-noise currents. Drag to warp the field; tune turbulence with the slider. |
| **Murmuration** | ~150 boids flock via Reynolds' separation, alignment, and cohesion rules. Mouse acts as a soft attractor. |
| **Conway's Garden** | Conway's Game of Life with smooth cell birth/death transitions. Includes presets: Glider, Pulsar, Gosper Glider Gun. Click and drag to paint cells. |
| **Recursive Botany** | An L-system fractal tree that sways in simulated wind. Control depth, branch angle, and wind intensity. |
| **Mandelbrot** | Click to zoom into the Mandelbrot set (shift-click to zoom out). Smooth escape-time colouring, async row-by-row rendering. |
| **Synaesthete** | A 4-octave Web Audio synthesizer. Choose oscillator waveform, shape the ADSR envelope, and watch the frequency spectrum visualised in real time. |
| **Labyrinth** | Recursive-backtracker maze generation with animated BFS pathfinding. Regenerate, resize, and solve again. |
| **Gray–Scott** | CPU-based Gray–Scott reaction-diffusion simulation. Click and drag to seed chemical B. Produces coral, spots, and mitosis-like patterns. |
| **Physarum** | ~5 000 slime-mould agents leaving pheromone trails that diffuse and decay into delicate neural lacework. |
| **Oracle** | A Markov-chain poetry engine trained on Dickinson, Keats, Whitman, and Blake. Each invocation weaves a new verse, word by word. |

---

## Design

| Token | Value |
|---|---|
| Background | `#0B0A12` |
| Card background | `#15131F` |
| Foreground | `#EDE6D3` |
| Accent (amber) | `#D4A24C` |
| Accent 2 (teal) | `#5FB3A8` |
| Heading font | IM Fell English SC |
| Body font | Spectral |

---

## Running locally

No build step required. Just open the file:

```bash
open index.html
# or
python3 -m http.server 8080   # then visit http://localhost:8080
```

---

## Deployment

The site is deployed via **GitHub Pages** from the `main` branch root.

---

## Tech notes

- Pure vanilla JS — no libraries, no bundler, no TypeScript.
- Each simulation module is a self-contained IIFE that pauses via `IntersectionObserver` when scrolled out of view.
- Canvases read `devicePixelRatio` for sharp rendering on retina displays.
- Web Audio is lazily initialised on first user gesture.
- The Mandelbrot renderer processes rows in `requestAnimationFrame` chunks to keep the UI responsive during deep zooms.
- Gray–Scott uses two interleaved `Float32Array` buffers for the reaction-diffusion step.

---

*Built with Claude Code.*
