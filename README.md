# Dead Grid Defense

A single-file 3D zombie tower defense game built for Chrome.

## Play

Open `index.html` in Chrome. The game uses Three.js from a CDN, so the first load needs internet access.

## Features

- 3D zombie path, base, fog, graves, fences, towers, mines, beams, and explosions
- Basic turret, sniper tower, and grave mine defenses
- Live placement preview with valid and invalid placement feedback
- Upgrade and recycle flow for placed defenses
- Wave progression with faster, tougher, and boss infected
- Generated Web Audio sound effects with no external audio files
- Pause, speed control, sound toggle, wave intel, and base repair

## Controls

- Select a defense from the build bar
- Move over the field to preview placement
- Click valid ground to place
- Click an existing defense to upgrade or recycle
- Press `Esc` to cancel placement

## Tech

Everything is contained in `index.html`.

- Three.js for the 3D scene
- Web Audio API for generated sound effects
- Plain HTML, CSS, and JavaScript
