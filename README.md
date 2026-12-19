# Sylphold

Sylphold is a collection of self-contained, single-file web apps.
Every app is one HTML file with its CSS, JS and assets inlined, so it can be
opened directly or served as a static file.

## Structure

- `index.html` - Sylphold 3D magazine studio (main site)
- Standalone apps, each served at its own path:
  - `go/` - Go 19x19 board with an MCTS reasoning assistant
  - `math/` - MathPath, an adaptive CCSSM math tutor (K through graduate)
  - `news/` - Hacker News reader with Traditional Chinese translation
  - `pkbl/` - PKBL 3D doubles
  - `qbt/` - Qubit Sphere (Bloch sphere visualizer)
  - `siph/` - The Silicon Photonic Chip field guide
  - `starship/` - Starship Odyssey 3D mission simulator
  - `sudoku/` - Sudoku
  - `vs/` - Virtual Silicon interactive demo
  - `was/` - World Acumen Shift (16x16 Sudoku)
  - `wes/` - Woodside Navigator
- `CNAME` - custom domain (sylphold.com) for GitHub Pages

Example URLs: `https://sylphold.com/math/`, `https://sylphold.com/go/`

## Deploy

GitHub Pages serves this repository directly from the `main` branch root.
No build step is required.
