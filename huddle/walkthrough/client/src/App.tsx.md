# `client/src/App.tsx`: providers and the start-up session check

> Rewritten in M4. The M0 version was a single "API: up/down" page; the concepts it introduced
> (components, `useState`, `useEffect` and its cleanup) are explained in the M0 summary and reused here.

## What this file is for
Wraps the app in the Redux `Provider`, checks the session once at start-up, and renders the router.

## Concepts first used here

### Provider (React context)
`<Provider store={store}>` puts the store in React **context**: any component below can reach it
with `useAppSelector`/`useAppDispatch` without passing it through props.

### Dependency injection for tests
`App` takes `store` and `router` as props instead of creating them. `main.tsx` passes a browser
router; tests pass a fresh store and a **memory** router at any URL (`test/render.tsx`).

### `useEffect` with StrictMode
In development StrictMode runs every effect twice (mount → cleanup → mount). `SessionBootstrap`
would call `refreshSession` twice, but the second call joins the first one's in-flight promise
(the mutex in `baseQuery.ts`), so only one request is sent. Two rotations of the refresh token on
every page load would be wasteful.

## Block by block
- `SessionBootstrap`: on mount, `refreshSession(dispatch)` → status becomes `authenticated` or
  `anonymous`. `void` marks the promise as deliberately not awaited (lint rule). It renders its
  children straight away; `RequireAuth` decides what to show while status is `checking`.
- `App`: `Provider` → `SessionBootstrap` → `RouterProvider`. `router ?? createBrowserRouter(routes)`
  is a fallback default.

*Remove `SessionBootstrap` and:* every reload looks like a logout: status stays `checking` forever
and protected pages show a spinner.

## Updated in M5
`App` takes a `realtime` prop and wraps the router in `<RealtimeProvider realtime={realtime}>`,
inside the Redux `Provider` (the provider reads `auth.status` from the store). Tests pass a realtime
object built on a fake socket.

## Updated in M6

`App` takes a `calls` prop (the call manager) and provides it with `<CallContext value={calls}>`
inside the realtime provider, so any component can start or answer a call. Passed in rather than
created here so tests can inject one built with fakes.
