# Conceptual Labs — Landing Page

A static "coming soon" landing page for Conceptual Labs. Pure HTML/CSS — no build
step, no dependencies (fonts load from Google Fonts via CDN).

## Files
- `index.html` — the entire site
- `.nojekyll` — tells GitHub Pages to serve files as-is (no Jekyll processing)

## Run locally
Just open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages
1. Push this folder's contents to a GitHub repo.
2. In the repo: **Settings → Pages**.
3. Under **Build and deployment**, set **Source = Deploy from a branch**.
4. Pick branch **main** and folder **/ (root)**, then **Save**.
5. The site goes live at `https://<username>.github.io/<repo>/` within a minute or two.
