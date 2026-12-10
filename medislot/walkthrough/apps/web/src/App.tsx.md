# `apps/web/src/App.tsx`

## Purpose
M0 placeholder page: the mandatory demo banner, the project name, and a live
"API status" line. Real dashboards come in M6.

## React concepts introduced
- **Component**: a function that returns what to show (JSX).
- **State** (`useState`): a value React remembers between renders; changing
  it re-renders the component.
- **Effect** (`useEffect`): code that runs *after* rendering, used for
  things outside React like network calls. The `[]` means "run once on mount".

## Block by block
```ts
type Status = { kind: 'loading' } | { kind: 'ok'; text: string } | { kind: 'error'; text: string };
```
A **discriminated union**: the `kind` field tells TypeScript which variant
you have. You can't read `text` while `kind` is `'loading'`. Impossible
states (loading *and* error) can't be represented.

```ts
useEffect(() => {
  let cancelled = false;
  fetchReadiness().then(r => { if (!cancelled) setStatus(...) }).catch(...);
  return () => { cancelled = true; };
}, []);
```
The returned function is the **cleanup**, run when the component unmounts.
If the response arrives after that (StrictMode mounts, unmounts, mounts
again in development), the flag stops a stale update.

```tsx
<div role="alert" ...>Demo only – not for real medical bookings.</div>
```
Required by the brief on every page of the public demo. `role="alert"` makes
screen readers announce it.

The dot colour uses Tailwind classes chosen by `status.kind`. Tailwind
generates CSS only for class names it finds in the source, which is why the
full class names (`bg-green-500`) are written out, never built from pieces.

## What breaks if you remove…
| Line | Effect |
|---|---|
| `.catch` | API down → unhandled promise rejection, status stuck on "checking…" |
| cleanup / `cancelled` | Possible state update on an unmounted component (dev warning) |
