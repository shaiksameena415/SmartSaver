# SmartSaver (Demo PWA)

A browser app (PWA) that gives simple, multilingual savings recommendations for the SmartSaver project. It runs on any static server (e.g., VS Code **Live Server**) and works offline after first load.

## Features
- Mobile-first UI with light 3D glassmorphism.
- English/Hindi toggle.
- Simple recommendation engine using local `rates.json`.
- Text‑to‑Speech for the top recommendation.
- Installs to home screen (PWA), caches assets for offline use.
- Saves profile in localStorage.

## Quick Start
1. Download and unzip the project.
2. Open the folder in VS Code.
3. Right‑click `index.html` → **Open with Live Server** (or use any static server).
4. Use the left card to input your profile → **Get Recommendation**.

> This is a **demo**; the financial rates are sample values. Verify actual rates before using in production.

## Files
- `index.html` – UI + logic
- `rates.json` – Sample products and rates
- `manifest.json` – PWA manifest
- `service-worker.js` – offline caching
- `icons/` – app icons

## Customize
- Edit `rates.json` to add banks/schemes and current rates.
- Adjust scoring in `index.html` → `scoreProduct()` and `expectedReturn()`.
- Add more languages by extending the `STRINGS` constant.
