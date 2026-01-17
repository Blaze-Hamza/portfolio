# Copilot instructions for this repository

Purpose
- Help AI agents quickly make safe, correct edits to this small static portfolio.

Big picture
- This is a plain static site: a single HTML entry point (`index.html`) with a CSS file (`syles.css`) and a JS file (`script.js`). There is an `assets/` folder for images and other static assets. There is no build system, bundler, or package manager.

Key files
- `index.html` — main entry; currently minimal. Keep modifications focused here for layout and content.
- `syles.css` — project stylesheet (note: filename is intentionally `syles.css`, not `styles.css`). Do not rename without updating `index.html`.
- `script.js` — client-side JS (currently empty). Place DOM-ready logic at the end of `index.html` or use `defer`.
- `assets/` — images and static media; use relative paths (e.g., `assets/img.png`).

Developer workflow
- No build step. To preview: open `index.html` directly in a browser or use VS Code Live Server.
- Editing CSS and JS: update `syles.css` and `script.js` in-place. Keep edits small and test in-browser.

Conventions & gotchas
- Preserve the existing file names and locations. The repo relies on relative links from `index.html`.
- Keep `index.html` minimal and semantic. If adding scripts, prefer `<script src="script.js" defer></script>` or include scripts before `</body>`.
- Avoid introducing new toolchains or package.json unless explicitly requested by maintainers.

Examples (how to modify safely)
- Add stylesheet link to head:

  <link rel="stylesheet" href="syles.css">

- Add script right before `</body>`:

  <script src="script.js"></script>

Where to look next
- For visuals and assets, inspect `assets/`. For content changes, edit `index.html` and preview in browser.

If anything in this file is unclear or you want more detail (routing, accessibility checklist, test harness), tell me which area to expand.
