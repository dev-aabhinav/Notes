# `client/src/api/callsApi.ts`: call history and ICE servers

## What this file is for
Two RTK Query endpoints injected into the shared `api`.

## Concepts
- **`getCalls`** is an infinite query (pages with a cursor), tagged `Calls` so the call manager
  can refresh it after any call with `invalidateTags(['Calls'])`.
- **`getIceServers`** has `keepUnusedDataFor: 0`: the response holds TURN credentials that
  expire, so nothing should be cached. The manager also calls it with `forceRefetch: true` and
  `subscribe: false` (fetch now, don't keep a subscription).

## What would break if removed
- `keepUnusedDataFor: 0` / `forceRefetch`: a second call more than an hour later could reuse
  expired TURN credentials and fail on strict networks only, a very confusing bug.
