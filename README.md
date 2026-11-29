# Meridian Runway

A static shoppable runway page with six styled looks on a slate studio stage, numbered piece pins, camera zoom in the look view, an "In this look" panel with size pickers and a full-look bundle, and a local styling bag dialog.

## Run locally

Start any static HTTP server inside this folder (for example):

- Python: `python -m http.server 8080`
- Node.js: `npx serve .`

Then open `http://localhost:8080` in your browser. Use a local server rather than opening `index.html` over `file://` so JSON and asset requests work properly.

## Files

- `index.html` — Header, `<runway-section>` (six looks, pins, product cards, look view popup, prev/next controls), and `#bag-dialog`.
- `style.css` — Base section styles and the Meridian "Grid" skin block (`--mr-*` variables, hairline grid, camera zoom styles).
- `app.js` — `runway-section` custom element (carousel, pins, look view, size pickers, bundle, bag) and camera push-in add-on.
- `native-catalog.json` — Look and product catalog data.
- `assets/` — Model cut-outs (`640` and `1080` px WebP), product thumbnails, Meridian logo/mark SVGs, and `inter-600.woff2`.
- `CREDITS.md` — Notes on libraries, placeholder images, and fonts.
- `AGENTS.md` and `CLAUDE.md` — Project notes for AI coding agents.
