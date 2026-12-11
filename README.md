# Rakle Fashion House website

Static one-page site (HTML/CSS/JS, no build step). Hosted on Netlify, deployed from this repo.

- `index.html` – the whole site
- `assets/` – logo, look photos, CAC certificate

## Tracking
Google Tag Manager is installed once in `index.html` (search for `GTM-XXXXXXX` and replace it in both places).
All other tools (GA4, Meta pixel, etc.) are added inside the GTM dashboard, not in code.

## Deploy
Push to `main` and Netlify redeploys automatically.
