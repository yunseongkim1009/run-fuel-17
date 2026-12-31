# Run & Fuel — 17-Week Tracker PWA

A standalone, offline-capable daily running and nutrition tracker for a 17-week training block starting January 1, 2027. All progress (completed runs, km, food checks) is stored locally on the device in `localStorage` — there is no account or backend.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (UI + logic) |
| `manifest.json` | PWA metadata (name, colors, icon, standalone display) |
| `sw.js` | Service worker — caches the app shell for offline use |
| `icon.svg` | App icon |
| `icon-180.png` | iPhone home-screen icon (iOS does not accept SVG here); re-render it if `icon.svg` changes |
| `archivo.woff2` | Archivo typeface, trimmed to Latin characters and self-hosted so it works offline (licence in `archivo-LICENSE.txt`) |

## Deploy (free, HTTPS)

The app uses root-relative paths (`/manifest.json`, `/sw.js`, `start_url: "/"`), so it must be served from a domain root, not a subfolder.

**Vercel (recommended)**

1. Go to [vercel.com/new](https://vercel.com/new) and import this repository.
2. Framework preset: **Other**. Leave build command and output directory empty.
3. Deploy. Vercel serves `index.html` at the root automatically over HTTPS.

Netlify, Cloudflare Pages, or any static host that serves the repo at the domain root works the same way.

> Note: a GitHub Pages *project* site (`https://username.github.io/run-fuel-17/`) serves from a subfolder and would break the root-relative paths unless they are changed to relative ones.

## Add to iPhone Home Screen

1. Open the deployed URL in **Safari** on iPhone.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Launch it from the home-screen icon — it opens full-screen without Safari chrome and works offline after the first load.

## Updating

After changing any file, bump `CACHE` in `sw.js` (e.g. `run-fuel-v2` → `run-fuel-v3`) so installed copies pick up the new version on next launch.
