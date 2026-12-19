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

Example URLs: `https://sylphold.com/math/`, `https://sylphold.com/go/`

## Deploy

Hosted on **Netlify** as a static site:

- Build command: none
- Publish directory: `.` (repository root)
- Netlify deploys from this GitHub repository; the repository can be private
- Custom domain `sylphold.com` (and `www`) is configured in Netlify
- No build step is required

`CNAME` is a leftover from the previous GitHub Pages setup and can be removed
once the DNS cutover to Netlify is complete.

## Updating an app

1. Edit the relevant single HTML file (for example `math/index.html`)
2. Open it locally in a browser to test
3. Commit and push with GitHub Desktop (or `git push`)
4. Netlify redeploys automatically within a minute
5. Verify at `https://sylphold.com/...`

## Copyright

Copyright (c) 2026 Chintien Cheng. All rights reserved.
See [LICENSE](LICENSE). The apps are not open source and may not be copied,
redistributed or reused without written permission.
