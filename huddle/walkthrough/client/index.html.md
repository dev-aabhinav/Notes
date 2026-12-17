# `client/index.html`: the single HTML page

A single-page app has one HTML file; React draws everything inside `<div id="root">`.

- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: without it, phones
  render the page as a zoomed-out desktop page; required for responsive design.
- `<script type="module" src="/src/main.tsx">`: in dev, Vite serves and transforms this file on
  request; in the build, Vite replaces it with the hashed bundle (`/assets/index-XXXX.js`). The hash
  changes when the content changes, so browsers can cache files forever and still get updates.
- `favicon.svg` (in `public/`) is an original drawing for this project; listed in `docs/CREDITS.md`.

## Updated in M4: the no-flash theme script
```html
<script>
  try {
    var t = localStorage.getItem('huddle-theme');
    if (t !== 'light' && t !== 'dark') t = matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
    if (t === 'dark') document.documentElement.classList.add('dark');
  } catch (e) {}
</script>
```
- **Why inline, in `<head>`:** scripts in `<head>` without `async`/`defer` run before the body is
  painted. React's bundle loads later; if only React set the class, a dark-mode user would see a
  white page for a moment ("flash of incorrect theme").
- Same rules as `initialTheme()` in `themeSlice.ts`: saved choice, else the OS preference.
- `try/catch`: `localStorage` can throw in some privacy modes; the page must still load.
- `var` and plain ES5: the script isn't processed by Vite/TypeScript, so keep it boring.
- Security note: inline scripts conflict with a strict Content-Security-Policy (`script-src 'self'`).
  If a CSP is added for the frontend in M8/M9, this script needs a hash in the policy.
