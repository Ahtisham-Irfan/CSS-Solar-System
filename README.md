# CSS Solar System — Zero JavaScript

A fully animated, interactive solar system built with **pure CSS** — no JavaScript anywhere in this project.

## What makes this unique
Every bit of interactivity here — the speed control, the pause toggle, the "show labels" switch — runs entirely on CSS selectors: the checkbox/radio hack combined with the modern `:has()` selector. It's a demonstration of how much logic and interactivity CSS can express on its own, without a single line of script.

## Features
- 8 planets orbiting the sun at different speeds and distances, plus a moon orbiting Earth and a rotating asteroid belt
- Saturn's rings, glowing sun with a pulsing animation, and glow effects on several planets
- Two full randomly-generated starfields with independent twinkle animations
- Hover any planet or the sun to see its name (pure CSS tooltip via `attr()`)
- Speed control (slow / normal / fast) and a global pause toggle — both implemented with `:has()` reaching into a completely separate part of the DOM
- A "show labels" toggle that keeps all name tags visible at once
- Fully responsive via `vmin` units — the whole scene scales with the viewport
- Respects `prefers-reduced-motion`

## Files
- `index.html` — structure and the hidden radio/checkbox controls
- `style.css` — everything else: layout, animation, interactivity, starfield

## Run locally
Just open `index.html` in a modern browser (`:has()` requires Chrome 105+, Safari 15.4+, Firefox 121+ — all current browsers as of 2026).

## Deploy on GitHub Pages
1. Create a repo (e.g. `css-solar-system`)
2. Upload `index.html` and `style.css` to the repo root
3. Settings → Pages → serve from the `main` branch
4. Live at `https://<your-username>.github.io/css-solar-system`
