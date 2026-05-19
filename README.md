# Nail It · Rancho Santa Fe Rd

Static marketing site for Nail It (San Marcos, CA).

## Deploy to Netlify

**Option A — Drag &amp; Drop (easiest)**
1. Unzip this folder.
2. Go to https://app.netlify.com/drop
3. Drag the unzipped folder onto the page.

**Option B — Git deploy**
1. Push this folder to a GitHub repo.
2. In Netlify: "Add new site" → "Import from Git" → select repo.
3. Build settings are already configured in `netlify.toml` (publish dir = root).

## Structure
- `index.html` — the page
- `styles.css` — all styles
- `images/` — the three nail design photos
- `favicon.svg` — brand mark
- `netlify.toml` — deploy + headers config
- `robots.txt` — SEO

## Editing
Pure HTML/CSS — no build step. Open `index.html` in a browser to preview locally.
