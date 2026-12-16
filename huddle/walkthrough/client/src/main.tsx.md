# `client/src/main.tsx`: the browser entry point

`index.html` loads this file. It finds `<div id="root">` and tells React to render `<App />` inside it.

```tsx
createRoot(document.getElementById('root')!).render(<StrictMode><App /></StrictMode>);
```

- `createRoot` is React 18+'s API, which enables concurrent rendering.
- `!` (non-null assertion) tells TypeScript "this element definitely exists". `getElementById`
  returns `HTMLElement | null`; we know `index.html` contains it. If someone removed the div, React
  would throw at startup, which is a loud, obvious failure.
- `import './index.css'`: Vite bundles CSS imported from JS; Tailwind generates only the classes
  actually used.
- `StrictMode`: development-only double rendering/effects to surface bugs like effects without
  cleanup. Important for us in M5, where a missing cleanup means duplicate socket listeners
  (every message would appear twice). No effect in production builds.
