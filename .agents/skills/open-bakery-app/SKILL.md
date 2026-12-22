---
name: open-bakery-app
description: >-
  Use when opening, previewing, debugging, or verifying the Jai Dav Dharthu
  Bakery web app, its live Firebase Hosting deployment, or the Gemini AI
  Dashboard.
---

# Jai Dav Dharthu Bakery — Open & Verify Runbook

## Repository Map

- **Main static app**: `public/index.html`, `public/css/style.css`, `public/js/app.js`, `public/manifest.json` (matches `firebase.json` `"public": "public"`).
- **Root `index.html`**: Default Firebase Hosting boilerplate only — do **not** serve repo root as the main bakery app.
- **Demo guide**: `public/demo.html` (links to the live Firebase URL).
- **AI Dashboard**: `ai-dashboard.html` (exists at repo root only, not in `public/`). Expects Flask backend `scripts/server.py` on port `5000`.
- **Sibling repo `Jaidev-dharthubakery.com`**: Currently empty (no commits on `main`).

## Live Deployment Check

- **Firebase project**: `jai-dav-dharthu-bakery` (`.firebaserc`).
- **Live URL**: `https://jai-dav-dharthu-bakery.web.app`
- **Important**: The live deployment may be newer than local commit `615f137` (confirmed 84 KB HTML with extra stylesheets vs. 30 KB local `public/index.html`). Always compare before deploying.
- **Guest browsing**: The live site shows a fullscreen login overlay on load; click **"Browse as Guest →"** to enter the storefront.

## Verification Checklist

1. Check live URL status with `curl -sI -m 5 https://jai-dav-dharthu-bakery.web.app`.
2. For in-chat preview without `localhost`, keep/update a self-contained HTML artifact (no external Unsplash/font CDNs blocked by CSP).
3. Before launching `scripts/server.py`, verify:
   - Python syntax (`python3 -m py_compile scripts/server.py`) — known `SyntaxError` around line 96–113 (`try:` missing `except`/`finally`).
   - Flask/GenAI dependencies installed and `scripts/.env` contains `GOOGLE_API_KEY`.
4. Known baseline issues (do not mistake for new regressions):
   - Local `public/index.html`: missing `<link rel="manifest">` and `/favicon.ico`, and 7 Unsplash URLs (8 `<img>` tags) return 404.
   - Live Firebase site: 117/180 `<img>` tags have empty `src=""`, search input did not filter `"Truffle"`, and product detail modal shows `undefined (undefined reviews)`.
