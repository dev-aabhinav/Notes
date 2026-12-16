# `client/index.html`: the single HTML page

A single-page app has one HTML file; React draws everything inside `<div id="root">`.

- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: without it, phones
  render the page as a zoomed-out desktop page; required for responsive design.
- `<script type="module" src="/src/main.tsx">`: in dev, Vite serves and transforms this file on
  request; in the build, Vite replaces it with the hashed bundle (`/assets/index-XXXX.js`). The hash
  changes when the content changes, so browsers can cache files forever and still get updates.
- `favicon.svg` (in `public/`) is an original drawing for this project; listed in `docs/CREDITS.md`.
