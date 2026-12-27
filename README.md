# Catacomb Jewel — Multi-Level 3D Underground Maze

A multi-tier 3D first-person underground stone maze game built with Three.js, designed for Safari (iOS, iPadOS, macOS) and easy hosting on GitHub Pages.

## What's New
- **Multi-level catacombs (Lower Vault + Upper Tier)**: explore stepped staircases going up and down, timber/stone bridges spanning open corridors, and railed balconies looking onto lower levels.
- **Expanded vertical look**: swipe up/down to inspect balconies and lower vaults (or tap the `⌖` button to re-level your horizon).
- **Floor-aware HUD & minimap**: shows your current tier (`Lower Vault`, `Stepped Stairs`, `Upper Balcony`, `Stone Bridge`) and colour-codes stairs (gold) and bridges (teal) on the minimap.
- **Surface-aware footstep audio**: distinct stone, timber bridge, and water puddle footsteps.

## Features
- 5 procedural mossy stone wall variants with bump maps and corner cobwebs.
- Animated GLSL torch flames, glowing embers, and flickering point lights.
- Scurrying rats, floor/ceiling spiders, and swooping bats with procedural Web Audio.
- Jewel heist at the centre unlocking the iron-bound exit door at the far end.
- Safari pinch-zoom and double-tap zoom protection + virtual joystick.

## Upload to GitHub Pages
1. Create a new repository on GitHub.
2. Extract `catacomb-jewel-multilevel.zip` and upload `index.html` and `README.md` to the repository root.
3. Go to **Settings → Pages**, set **Source** to **Deploy from a branch** (`main` / `/`), and save.
