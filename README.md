# Scarlett's Babysitting Website

A simple, static one-page website. No build step, no server required.

## Preview locally

Just open `index.html` in a browser, or run a local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## What to personalize before going live

Search `index.html` for anything wrapped in `[brackets]` or styled in red italics (class `placeholder-note`) — these are the placeholders to replace with real info:

- **Hero** — `[Your City/Neighborhood]` (service area shown under the headline)
- **About** — the bracketed bio placeholder, plus the `[Add certification...]` badge (only add real certifications you actually have, e.g. CPR/First Aid)
- **Services → Babysitting card** — `[Add age range you're comfortable sitting for]`
- **Contact section**:
  - `mailto:[email@example.com]` → replace with the real email, in both the `href` and the visible text
  - `tel:+10000000000` → replace with the real phone number, in both the `href` (digits only, e.g. `tel:+15551234567`) and the visible text
  - `[Add service area / typical availability...]`

## Structure

- `index.html` — all page content and sections
- `css/style.css` — colors, layout, light/dark theme (CSS variables)
- `js/script.js` — mobile menu toggle + dark mode toggle (remembers choice via `localStorage`)

## Dark mode

A toggle button in the nav (sun/moon icon) switches between light and dark. It defaults to the visitor's OS preference, then remembers their choice. Colors are defined once as CSS variables at the top of `style.css` — light mode uses vivid red/purple, dark mode swaps in muted/desaturated versions on a charcoal background.

## Deploying

Since this is a static site with no backend, you can host it for free on any of:
- Netlify (drag-and-drop the folder, or connect a git repo)
- GitHub Pages
- Vercel
