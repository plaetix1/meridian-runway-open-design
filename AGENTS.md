# AGENTS.md: Meridian Runway

Instructions for AI coding agents (Codex, Claude Code, Cursor and others) working in this folder. The person you are working with always has the final say: when their request and these notes disagree, follow them.

## Project

A shoppable runway section for fashion stores: six styled looks on a slate studio stage, numbered pins on every piece, a camera that pushes in on the tapped piece, an "In this look" panel with sizes and a full-look bundle, and a bag drawer.

- Stack: static HTML, CSS and vanilla JavaScript with a `runway-section` custom element, no build step and no libraries
- `README.md` is the project guide. `CREDITS.md` lists asset and font notes.

## Run it

   - With Python (already installed on Mac and Linux): `python3 -m http.server 8080`
   - Or with Node.js: `npx serve .`

Then open `http://localhost:8080` (with `npx serve`, use the address it prints).

## Where things are

- `index.html`: the page: header, the `<runway-section>` with its six looks, pins and product cards, and the bag dialog.
- `style.css`: all styles. The base section styles come first; the Meridian skin (slate stage, hairline grid, mono labels, camera zoom) is the block that starts with the comment `Meridian SS27: "Grid" skin` near the end.
- `app.js`: the `runway-section` custom element (look carousel, pins, look view, size pickers, bundle, bag) plus two small add-ons at the end: the live data box in the grid and the camera push-in.
- `native-catalog.json`: the looks and the products in each look.
- `assets/`: model cut-outs (640 and 1080 px WebP), product thumbnails, the Meridian logo and mark, and the Inter 600 font file.
- `README.md` (this guide), `CREDITS.md`, and `AGENTS.md` plus `CLAUDE.md` (instructions for AI coding agents).

## How to change things

- **Section colours, type sizes and spacing:** edit the CSS variables in the `style` attribute of `<runway-section>` in `index.html` (for example `--rw-c-panel`, `--rw-h-d` headline size on desktop, `--rw-h-m` on mobile, `--rw-panel-w` panel width).
- **Meridian skin:** the slate stage gradient, grid lines, pin frames, panel greys and mono labels live in the last block of `style.css`. The main colours are variables at its top: `--mr-ink` `#15191e`, `--mr-slate` `#2b3038`, `--mr-cool` `#eef0f2`, `--mr-cool-2` `#dfe3e7`, `--mr-rule` `#c9cfd5`.
- **Looks and products:** each look is a block inside `<runway-section>` in `index.html` (model image, pins with `left`/`top` percentages, and its product cards). `native-catalog.json` lists the same looks and products; keep both in step when you add or remove a piece.
- **Pin positions:** each pin's `left` and `top` percentages place it on the model image. The camera zoom centres on that same point, so moving a pin also moves where the camera goes.
- **Images:** replace the files in `assets/` and keep the names, or update the paths. Model images are transparent WebP cut-outs at 640 and 1080 px wide.
- **Camera zoom strength:** in the camera add-on at the end of `app.js`, change the zoom factor (2.3 on desktop, 2 under 750 px wide).
- **Text:** headline, subline, look names and product copy are plain text in `index.html`.
- **Fonts:** headings use the bundled Inter 600 and the labels use the system monospace font. Replace them with fonts you own or license if your project needs others.
- **Breakpoints:** the layout changes at 1099 px, 749 px and 374 px wide, plus short landscape screens (search for `@media` in `style.css`).

## Motion

- All motion is plain CSS transitions and vanilla JavaScript; there are no animation libraries.
- The look carousel, model morph and autoplay live in the `runway-section` class in `app.js`. Autoplay speed is the `data-speed` attribute (milliseconds) on `<runway-section>`; `data-autoplay="false"` turns it off.
- The camera push-in is a CSS transform on the model in the look view, eased over 0.9 s.
- If a visitor has **Reduce motion** turned on in their system settings (the `prefers-reduced-motion` setting), autoplay and the camera transition are disabled.

## Rules for this project

- Keep it a static site with no build step unless the user asks to port it.
- Section behaviour lives in the `runway-section` class in `app.js`; the grid data box and the camera push-in are separate add-ons at the end of the file that wrap the element's methods. Change behaviour there instead of rewriting the class.
- Colours come from the `--rw-*` variables on `<runway-section>` and the `--mr-*` variables in the Meridian block of `style.css`. Change those instead of hard-coding values.
- Pins, product cards and the catalogue must stay in step: a pin number matches a card number in the same look, and `native-catalog.json` lists the same products.
- Keep keyboard focus, `aria` labels and the `prefers-reduced-motion` handling when you change interactions.
- Keep the current look and motion unless the user asks to change them. Before a large change, say what you plan to do.
- Every animation you add or change must keep working with `prefers-reduced-motion` and when its script fails to load.
- If the user changes the fonts, use ones they own or have a license for, and never download font files they did not provide.
- When you add a library, font or image, add it to `CREDITS.md` with its version and license.
- Do not add analytics, tracking or other third-party scripts unless the user asks for them.

## Check your work

1. Serve the folder and open every section of the page.
2. Make sure the browser console shows no errors and no file returns 404.
3. Check the layout at 390 px and 1440 px wide.
4. Turn on reduced motion in the operating system and check that the content still appears.
