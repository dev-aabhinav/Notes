# `client/src/App.tsx`: placeholder home page that checks the API

## What this file is for

The only page in M0. It proves the whole chain works end to end: browser → Vite dev server (or
Vercel later) → `/api` proxy → Express → response. The real app replaces it in M4.

**Hostel analogy.** Before the hostel opens, you pick up the room's internal phone and dial the
office: if someone answers, the line works. The page shows "API: up" or "API: down".

## Concepts first used here

### React component
A function that returns JSX (HTML-like syntax that compiles to `React.createElement` calls).
React calls it to get what to show, and calls it again whenever its state changes ("re-render").

### `useState`
`const [apiStatus, setApiStatus] = useState<ApiStatus>('checking')` keeps a value between renders.
Calling `setApiStatus('up')` stores the new value and schedules a re-render. `<ApiStatus>` tells
TypeScript the only allowed values.

### `useEffect`
Runs code **after** React has put the component on screen; used for side effects (network calls,
subscriptions, timers). The second argument `[]` means "run once after the first render". The
function it returns is the **cleanup**, run when the component is removed (and, in development
StrictMode, once right after mounting to expose missing cleanups).

### `import.meta.env`
Vite replaces `import.meta.env.VITE_...` with values from `.env` files at build time. Only
variables starting with `VITE_` are exposed, and everything exposed ends up in public JavaScript.

## Block by block

```tsx
type ApiStatus = 'checking' | 'up' | 'down';
```
A union of string literals: the status can only be one of these three. A typo like `'Up'` is a compile error.

```tsx
const API_BASE = import.meta.env.VITE_API_BASE_URL ?? '/api';
```
Defaults to the relative path `/api`, which hits the same origin as the page. ADR 0011 explains
why the API is kept same-origin (first-party refresh cookie).

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`${API_BASE}/health`, { signal: controller.signal })
    .then((res) => setApiStatus(res.ok ? 'up' : 'down'))
    .catch((err: unknown) => {
      if (err instanceof DOMException && err.name === 'AbortError') return;
      setApiStatus('down');
    });
  return () => controller.abort();
}, []);
```

- `fetch` returns a promise of a `Response`. `res.ok` is `true` for status 200–299.
- `fetch` only rejects on **network** failure (server unreachable, CORS block). An HTTP 500 still
  *resolves*, which is why we check `res.ok` in `.then` *and* handle `.catch`.
- `AbortController`: the cleanup calls `controller.abort()`, which cancels the request if the
  component disappears first. The cancelled fetch rejects with an `AbortError`, which we ignore,
  because it is not "API down", just "nobody is waiting any more".
- In development, React StrictMode mounts → cleans up → mounts again, so you see one aborted request
  and one real one in DevTools. That is expected; it proves the cleanup works.

```tsx
<main className="flex min-h-screen ... dark:bg-slate-950 dark:text-slate-100">
```
Tailwind utility classes: `flex` (flexbox), `min-h-screen` (at least the viewport height),
`dark:` variants apply when `<html class="dark">` (set up in `index.css`).

```tsx
<p role="status">API: <span data-status={apiStatus}>{apiStatus}</span></p>
```
`role="status"` makes screen readers announce changes politely. `data-status` gives tests and CSS
a stable hook.

## Tests (`App.test.tsx`)

| Case | Expectation |
|---|---|
| `/api/health` returns 200 | shows "up"; fetch was called with `/api/health` |
| network failure | shows "down" |
