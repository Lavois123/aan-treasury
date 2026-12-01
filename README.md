# AAN Treasury – installable phone app

Front page that makes the Atlanta All Nations SDA Church Treasury app installable on phones
(church icon, full-screen launch, splash). The forms, data and admin still run in Google Apps Script.

## Publish on GitHub Pages (free)
1. Create a **public** repository (e.g. `aan-treasury`).
2. Upload every file in this folder to the repository root.
3. Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save.
4. After about a minute the app is live at `https://<your-github-name>.github.io/aan-treasury/`.

## Install on a phone
- **Android (Chrome):** open the link → tap **Install** (or ⋮ → Install app).
- **iPhone (Safari):** open the link → **Share** → **Add to Home Screen**.

## Custom web address (optional)
Add a `CNAME` file containing e.g. `treasury.yourchurch.org`, then point a CNAME DNS record for that
name to `<your-github-name>.github.io`.
