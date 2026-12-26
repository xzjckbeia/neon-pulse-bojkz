# NEON PULSE by BOJKZ

A fast, addictive, single-player H5 arcade game. One orb, endless red shards, golden stars, near-miss combos and a dash that smashes through danger. Runs in any modern browser - no assets, no backend, no runtime dependencies.

## How to play

- **Move:** mouse, touch drag, WASD or arrow keys
- **Dash:** mouse click, Space, or the on-screen DASH button (smashes shards while dashing)
- **Pause:** P / Esc or the pause button - **Mute:** M or the SOUND button
- **Goal:** survive as long as you can. Collect stars (+50 x combo), skim shards for NEAR MISS bonuses, grab the green shield for one free save. Speed and spawn rate keep rising; your best score is saved locally.

## Run locally

```bash
npm install
npm run dev
```

Or simply open `index.html` in a browser - the whole game is one self-contained file.

## Publish to itch.io / CrazyGames

1. `npm run build`
2. Zip the **contents** of `dist/` (so `index.html` is at the zip root).
3. Upload the zip as an HTML5 game on itch.io, or submit it through the CrazyGames developer portal.

The Vite config uses a relative base (`./`), so the build works from any sub-path or iframe. Suggested listing: title **NEON PULSE**, author **BOJKZ**, genre Arcade / Hyper-casual, tags: neon, dodge, dash, one-button, high-score.

## Tech

Vanilla HTML/CSS/JS + Canvas, WebAudio bleeps, `localStorage` best score. English UI. Responsive, touch-friendly, pauses automatically when the tab is hidden.
