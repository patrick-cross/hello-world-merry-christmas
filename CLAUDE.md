# Interactive Christmas Tree

## Stack
- One file: `index.html` with inline CSS and JS.
- Plain HTML/CSS/JavaScript. No build step, no libraries, no package manager.
- Must work by opening the file directly and on GitHub Pages.

## Rules
- Keep everything in `index.html` unless a task says otherwise.
- Reuse the blue gradient body background and the `createSnowflake()` falling snow.
- Page content sits in `.container` (z-index: 1) so it stays above the snow.
- The tree is one inline SVG with `id="tree"` and a viewBox (0 0 200 250).
  Ornaments go inside this SVG in a later task.
- The page must fit the screen with no scrolling (body has `overflow: hidden`):
  check 360px phones, short landscape screens, tablet and desktop.
- No console errors.
- Log every change in `editsummary.txt` (newest first).
