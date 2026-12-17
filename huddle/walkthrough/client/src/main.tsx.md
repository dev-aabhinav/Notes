# `client/src/main.tsx`: browser entry point

> Updated in M4 (it used to render `<App />` with no arguments).

## What this file is for
The file Vite loads first (`index.html` → `<script src="/src/main.tsx">`). It creates the store and
the browser router once, applies the theme, and mounts React into `<div id="root">`.

## Block by block
- `import './index.css'`: Vite bundles the Tailwind CSS.
- `makeStore()`: one store for the lifetime of the tab.
- `applyTheme(store.getState().theme.theme)`: makes sure `<html class>` and `localStorage` match the
  store at start-up (the inline script in `index.html` already set the class; this keeps them
  consistent). Side effect: the starting theme gets saved even if it came from the OS preference.
- `createBrowserRouter(routes)`: uses the real URL bar and history (`pushState`).
- `createRoot(...).render(<StrictMode>...)`: React 18+ root API. `!` tells TypeScript the element
  exists (it's in `index.html`).

### Concept: StrictMode
Development only: renders and runs effects twice to expose effects without cleanup. It's why the
refresh mutex matters even on a single page load (see `App.tsx.md`).

## Updated in M5
`const realtime = createRealtime(store)` creates the one socket for the tab (not connected yet)
and passes it to `App`. Created at module level, like the store, so it exists exactly once.

## Updated in M6

`createCallManager(store, realtime.socket)`: one manager for the app's lifetime, sharing the
realtime socket (signaling) and the store (call state), passed to `<App calls={calls}>`.
