# Praline Cell Pro

[![CI](https://github.com/sergiudanstan/praline-cell-pro/actions/workflows/ci.yml/badge.svg)](https://github.com/sergiudanstan/praline-cell-pro/actions/workflows/ci.yml)
[![CodeQL](https://github.com/sergiudanstan/praline-cell-pro/actions/workflows/codeql.yml/badge.svg)](https://github.com/sergiudanstan/praline-cell-pro/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sergiudanstan/praline-cell-pro/badge)](https://scorecard.dev/viewer/?uri=github.com/sergiudanstan/praline-cell-pro)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A browser digital twin of an artisan praline packing cell. A delta robot picks pralines from the belt as they leave the cooling tunnel and places each one in one of two nests. Two SCARA robots, one on each side, take a praline from their nest, inspect it over a camera, and place it in a gift box according to the recipe. Pralines that fail inspection go to a reject bin. A full box leaves on its exit belt.

**[Launch the interactive twin](https://sergiudanstan.github.io/praline-cell-pro/)** · [Releases](https://github.com/sergiudanstan/praline-cell-pro/releases)

> Educational browser simulation. Cycle timings, clearances and interlocks are modeled estimates, not validation of physical robot equipment, food safety, or industrial commissioning.

## Packing process

```mermaid
flowchart LR
  A[Cooling tunnel and belt] --> B[Delta pick]
  B --> C[Left nest]
  B --> D[Right nest]
  C --> E[SCARA A]
  D --> F[SCARA B]
  E --> G[Vision inspection]
  F --> G
  G -->|Pass| H[Gift box]
  G -->|Reject| I[Reject bin]
  H --> J[Exit belt]
```

Explore the program sequence, robot joints, timing report and belt-index what-if panel. The simulated model illustrates coordinated resource allocation and recipe-based packing without requiring real hardware.

## Quick start

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/` in a WebGL-capable browser. The generated page loads pinned Three.js r186 modules from a CDN and a local display asset; network access is required. Serving the folder over HTTP is recommended.

## What is in this build

- Robots sized from published envelope data: a three-arm delta and two SCARA arms, with joint limits and inverse kinematics
- An aluminium slot-8 guard frame: polycarbonate doors, a delta bridge, a stack light and an HMI
- PBR materials, a room environment and ambient occlusion
- Belt-timing what-if: the cycle, interlocks and clearances are recomputed when the index time changes (0.70 s → 42.51 s, 1.80 s → 49.56 s, 2.80 s → 67.56 s)

## Checks

```sh
node tools/build.mjs           # concatenate src/ into index.html
node tests/run.mjs             # schedule, recipe, mutexes, IK, joint limits, clearance
node tests/run.mjs --perturb   # drops the nest interlock: mutex and clearance checks must fail
node tools/shots.mjs           # stills, console errors, frames per second
node tools/record.mjs          # cycle films (see below)
```

## CAD robots

The public page loads `cad/t3.glb` onto both SCARA arms. Add `?cad=0` to keep the procedural robots. Epson and T3-401S are trademarks of their owners.

See [tools/cad/README.md](tools/cad/README.md) for how the display model is produced. The original STEP download stays out of git. The optional local recording script can produce `praline_cell_pro.mp4` (`?cad=0`) and, if its local CAD input exists, `praline_cell_pro_cad_local.mp4`. These generated recordings are not release assets.

## Layout

`src/page.html` is the shell. `src/js/*.js` are concatenated in lexical order into one module by `tools/build.mjs`. `index.html` is generated. Do not edit it by hand.

## Development

```sh
npm ci --ignore-scripts      # test tooling only (playwright-core); the page has no npm dependencies
npm run build                # regenerate index.html from src/ (CI fails if the committed index.html differs)
npm test                     # cell logic checks (node tests/run.mjs)
npm run test:perturb         # must FAIL: proves the checks can fail
npm run test:smoke           # headless Chrome: page errors, scene, playback, views, what-if panel
```

Edit `src/`, run `npm run build`, and commit `index.html` together with the source change.

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md).

## License and credits

Source: [MIT](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.md) and [CAD display model notes](tools/cad/README.md) for additional attribution.
