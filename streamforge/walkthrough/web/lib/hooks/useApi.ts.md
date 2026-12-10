# `web/lib/hooks/useApi.ts`

## What this file is for (plain English first)
One standard way for a page to say "fetch this from the box office and tell
me: still waiting, here it is, or it went wrong". Every page uses it, so
every page handles loading and errors the same way.

## Concepts introduced here
- **Custom hook**: a function starting with `use` that uses React hooks
  inside; reusable stateful logic.
- **Client-side data fetching**: pages fetch in the browser after they
  load (not on the server). Simpler with our cookie session through the
  `/api` rewrite, and the pages show skeletons meanwhile. Trade-off: no
  server-rendered HTML for search engines (fine for a demo; noted in ADR
  0026).
- **Keying the result by path**: the stored result remembers which path it
  is for. If you go from video A to video B, A's data is ignored at once
  and `loading` becomes true, without a reset inside the effect (which
  the lint rule flags) and without ever showing A's title on B's page.
- **Race guard**: answers arriving after the path changed are dropped.
- **`nonce` to reload**: bumping a number re-runs the effect.

## Block by block
- `useApi<T>(path | null)`: `null` = fetch nothing (e.g. id not known yet).
- The effect fetches `path`, sets `{path, data}` or `{path, error}`.
- `mine` = the result only if it belongs to the current path.
- Returns `{data, error, loading, reload}`.

## What would break if removed
Each page would reimplement fetching, and the subtle "old data on the new
page" and "answer after unmount" bugs would come back one page at a time.
