# `apps/web/src/lib/use-async.ts`

## Purpose
A hook that loads data for a page and tracks the three states every screen
must show: **loading, error, data** (which may be empty), plus `reload()`.

```ts
const doctors = useAsync((signal) => api('/api/doctors?…', { signal }), [query]);
```

## How it works
- State `{ data, error, loading }` and a `version` counter; `reload()` bumps it.
- `useEffect` runs when the caller's `deps` (or `version`) change:
  - a new `AbortController` per load; `signal` goes into `fetch`;
  - on success/failure, update state **only if not aborted**;
  - cleanup `controller.abort()`.

## The race it prevents
Type "Me", then "Meera": two requests. If "Me" answers last, it would
overwrite the "Meera" results. Aborting the old request when deps change
means a stale answer can never land. Also avoids setting state after unmount.

## Note on deps
`load` is a new function every render, so it's deliberately not a dependency;
the caller's `deps` say when to reload. (No eslint react-hooks plugin is
configured, so there's no warning to silence.)

## Why not TanStack Query?
Caching, retries, devtools are nice, but this app needs ~30 lines. See ADR 0019.
