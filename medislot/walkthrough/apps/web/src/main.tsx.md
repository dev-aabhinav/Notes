# `apps/web/src/main.tsx`

## Purpose
The browser entry point: finds `<div id="root">` in `index.html` and renders
the React app into it.

```ts
createRoot(document.getElementById('root')!).render(<StrictMode><App /></StrictMode>);
```
- `createRoot` is React 18+'s way of attaching React to a DOM element.
- `!` (non-null assertion) tells TypeScript "this element definitely exists".
  It does: it's in `index.html`. If it didn't, the page would be blank anyway.
- `StrictMode` (development only) runs components and effects **twice** to
  expose bugs like missing cleanup. That's why `components/ApiStatus.tsx` (formerly `App.tsx`) has a `cancelled` flag.

`import './index.css'` makes Vite include Tailwind's generated CSS.
