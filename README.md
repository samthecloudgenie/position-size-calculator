# Position Size Calculator

A small installable web app (PWA) that works out lot size from account size, risk, entry, stop loss and the MT5 contract size. Plain HTML/CSS/JS, no build step.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (markup, styles, logic) |
| `manifest.json` | Makes it installable (name, icons, colours) |
| `service-worker.js` | Offline support and caching |
| `geist-latin.woff2` | Self-hosted font, so it works offline |
| `icon-*.png`, `apple-touch-icon.png` | App icons |
| `vercel.json` | Small header config for Vercel |

## Run locally

Service workers need `http://localhost` or HTTPS, so don't just double-click the file.

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Put it on GitHub

```bash
git init
git add .
git commit -m "Position size calculator PWA"
git branch -M main
git remote add origin https://github.com/<your-username>/position-size-calculator.git
git push -u origin main
```

## Deploy on Vercel

1. Go to vercel.com and sign in with GitHub.
2. Add New > Project, then import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Deploy. Every push to `main` redeploys automatically.

## Custom domain

Project > Settings > Domains > Add. Vercel shows the exact DNS records to add at your registrar, then issues HTTPS automatically.

## Changing colors

Open `index.html` and look for the block labelled `THEME COLORS` near the top. Every color in the app is a named value there (page background, cards, inputs, main green and so on). Change a hex value, save, and refresh. Then `git add .`, `git commit`, `git push` to publish it.

## Changing things later

- If you rename or add cached files, add them to `PRECACHE` in `service-worker.js` and bump `VERSION`.
- Instrument list, contract-size defaults and profit-currency handling live at the top of the script in `index.html`.
- Settings (account size, risk, per-instrument contract sizes) are remembered in the browser's local storage.
