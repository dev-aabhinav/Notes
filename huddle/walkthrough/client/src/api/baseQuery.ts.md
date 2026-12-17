# `client/src/api/baseQuery.ts`: adding the token, and refreshing it once

## What this file is for
Every API call from the browser passes through here. It:
1. builds the URL from `API_BASE`,
2. sends cookies and the in-memory access token,
3. on a 401, refreshes the token **once** (shared between all callers) and retries the request once,
4. logs the user out if the refresh fails.

It also exports `refreshSession`, used at startup by `App.tsx`.

## Concepts first used here

### Hostel analogy: the ID card and renewing it
The **access token is the ID card** (valid 15 minutes). The **refresh cookie is the renewal slip**
kept in a sealed envelope (httpOnly: JavaScript can't open it) that the office reads itself. When the
guard (API) says "your card expired" (401), you take the slip to the office (`POST /auth/refresh`),
get a new card, and try the gate again.

Each renewal slip works once: the office takes it and gives you a new one (rotation). If three
friends each try to renew with the *same* slip, the second and third are holding a used slip.

### Base query
RTK Query separates "what to request" (each endpoint's `query`) from "how to send it" (the base
query). `fetchBaseQuery` is RTK's small `fetch` wrapper. We wrap it with our own function of the same
shape (`BaseQueryFn`), so every endpoint gets re-auth without knowing about it.

### `credentials: 'include'`
`fetch` doesn't send cookies by default on all setups. `'include'` makes it send them. The browser
still only attaches `huddle_rt` to `/api/auth/*` requests, because the cookie's `Path` is `/api/auth`.

### `prepareHeaders` and `getState`
Runs before every request; reads `state.auth.accessToken` and sets `Authorization: Bearer ...`.
The token comes from Redux memory, never from `localStorage` (ADR 0011).

### A promise as a mutex (single-flight)
```ts
let refreshInFlight: Promise<Session | null> | null = null;
refreshInFlight ??= (async () => { ... finally { refreshInFlight = null } })();
return refreshInFlight;
```
- `??=` assigns only if the left side is `null`/`undefined`. The **first** caller creates the
  promise; callers arriving while it runs get the **same** promise.
- `finally` clears it, so the next expiry (15 minutes later) starts a fresh refresh.
- JavaScript runs one thing at a time on the main thread, so there's no race between "check" and
  "assign": no real lock is needed.

```mermaid
sequenceDiagram
    participant A as feed request
    participant B as suggestions request
    participant R as refreshInFlight
    participant S as API
    A->>S: GET (old token) → 401
    B->>S: GET (old token) → 401
    A->>R: null? yes → start refresh
    B->>R: already set → await same promise
    R->>S: POST /auth/refresh (once)
    S-->>R: new token → dispatch(tokenRefreshed)
    R-->>A: session
    R-->>B: session
    A->>S: retry → 200
    B->>S: retry → 200
```

### Why not let each request refresh?
Rotation + reuse detection (ADR 0010/0023): a used refresh token presented again after 10 s revokes
the whole session family. Inside 10 s it's tolerated, but depending on timing is fragile. The test
`three requests failing at once trigger ONE refresh` proves the mutex.

## Block by block
- `API_BASE = \`${window.location.origin}/api\``: same origin in dev (Vite proxy) and prod (Vercel
  rewrite), so the cookie is first-party. Absolute because Node's `fetch` in tests can't resolve
  a bare `/api`.
- `refreshSession`: `res.ok` false → `loggedOut()`; success → `tokenRefreshed(session)`; network
  error → `loggedOut()` (otherwise the app would spin on "checking" forever when offline).
- `NO_REFRESH`: on `/auth/login` a 401 means *wrong password*, not *expired token*. Refreshing and
  retrying would be pointless (and could log in a different, cookie-holding user). `refresh` itself
  is listed so a failing refresh can't loop.
- `baseQueryWithReauth`: request → if 401 and not excluded → refresh → if it worked, retry **once**.
  If the retry also 401s, the error is returned as-is (no infinite loop).

*Remove the mutex and:* parallel 401s send several refreshes; most succeed thanks to the grace
window, but after a slow network moment you can get `REFRESH_REUSED` and a surprise logout.
*Remove `NO_REFRESH` and:* a wrong password triggers a refresh call each time.
