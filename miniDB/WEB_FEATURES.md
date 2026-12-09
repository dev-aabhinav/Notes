# TypeScript, React and web features used in the dashboard (M8)

The companion of `CPP_FEATURES.md` for `web/`. Each row says where it is first explained.

| Feature | One-line meaning | First explained in |
|---|---|---|
| TypeScript `interface` / `type` | describe the shape of an object | `walkthrough/web/src/lib/api.ts.md` |
| union of string literals | `"idle" \| "running"`: only these strings | `api.ts.md` |
| tuple types | `[number, number, boolean]`: a type per array position | `api.ts.md` |
| generics | `call<T>()` returns `Promise<T>` | `api.ts.md` |
| `async` / `await`, `Promise` | asynchronous code written top to bottom | `api.ts.md` |
| `??`, `??=`, `?.` | default if null/undefined; assign if null; call if defined | `api.ts.md` |
| `as` type assertion | "trust me": where type checking stops (JSON from the server) | `api.ts.md` |
| `as const` | keep literal values as their exact types | `walkthrough/web/src/App.tsx.md` |
| non-null assertion `!` | "this is not null" | `main.tsx.md` |
| `strict` mode, `tsc --noEmit` | type-check only; Vite strips types without checking | `tsconfig.json.md` |
| ES modules (`import` / `export`) | files as modules | `package.json.md` |
| JSX | HTML-like syntax compiled to function calls | `App.tsx.md` |
| function components, props | a component is a function of its inputs | `App.tsx.md` |
| `useState`, `useEffect` (+ cleanup) | state that re-renders; side effects after render | `App.tsx.md` |
| `useSyncExternalStore` | subscribe a component to a store outside React | `lib/live.ts.md` |
| `useCallback`, `useMemo` | keep a function / a computed value between renders | `tabs/Console.tsx.md`, `tabs/Tree.tsx.md` |
| `useRef` | a mutable box that survives renders without re-rendering | `tabs/Tree.tsx.md` |
| custom hooks | your own `useSomething` built from hooks (`usePoll`) | `tabs/BufferPool.tsx.md` |
| controlled inputs | React state is the input's value | `tabs/Console.tsx.md` |
| list `key`s | how React matches list items between renders | `components/EventFeed.tsx.md` |
| `lazy` + `Suspense` | load a component's code on first use | `App.tsx.md` |
| `StrictMode` | development checks: effects run twice to catch missing cleanups | `main.tsx.md` |
| `EventSource` | the browser's Server-Sent Events client; reconnects by itself | `lib/live.ts.md` |
| `fetch`, `Headers` | HTTP requests from the browser | `lib/api.ts.md` |
| `sessionStorage` | per-tab storage, cleared when the tab closes | `lib/api.ts.md` |
| URL hash routing | `#tree` selects a tab; back/forward work | `App.tsx.md` |
| SVG (`path`, `rect`, `title`) | vector drawing in the page; `<title>` is a tooltip | `tabs/Tree.tsx.md` |
| CSS custom properties, `prefers-color-scheme` | colour roles; light/dark from the OS | `styles.css.md` |
| CSS grid / flexbox | two-dimensional / one-dimensional layout | `styles.css.md` |
| ARIA roles and labels | what screen readers announce (tabs, alerts, live regions) | `App.tsx.md`, `tabs/Console.tsx.md` |
| Vite dev proxy | forward `/api` to the server during development | `vite.config.ts.md` |
| Vitest | unit tests for pure functions | `lib/live.ts.md` |
| Playwright locators and auto-waiting | find elements like a person does; wait instead of sleeping | `e2e/dashboard.spec.ts.md` |
