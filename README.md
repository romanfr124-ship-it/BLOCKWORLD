# BLOCKWORLD

A browser-based voxel sandbox built with Three.js.

## Play locally

Open `index.html` through a local web server (ES modules require HTTP):

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Controls

| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Look |
| Space | Jump |
| Left click | Mine a block |
| Right click | Place a block |
| 1–8 / mouse wheel | Select a block |
| Shift | Sprint |
| Escape | Release mouse / pause |

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for the Pages deployment to finish. The site will be published at:
   `https://romanfr124-ship-it.github.io/BLOCKWORLD/`

## Current build

- Procedurally generated rolling terrain
- Grass, dirt, stone, sand, wood, leaves, planks and brick blocks
- First-person mouse look, movement, sprint and jumping
- Block targeting, mining and placement
- Hotbar selection
- Trees, fog, sunlight and a changing daylight cycle

Three.js is loaded from jsDelivr, so an internet connection is required.
