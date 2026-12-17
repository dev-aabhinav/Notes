# `client/src/realtime/RealtimeProvider.tsx` and `context.ts`

## What these files are for
`RealtimeProvider` watches the session status and starts the socket when the user is
`authenticated`, stops it when `anonymous`. It puts the realtime object in React context so any
component can call `useRealtime()`.

## Concepts first used here

### Effects that follow state
`useEffect(() => { if (status === 'authenticated') realtime.start(); ... }, [status, realtime])`.
Login, logout, and the startup refresh all just change `auth.status`; the socket follows. While
`checking` (startup), nothing happens. `start()` ignores repeated calls.

### Why `context.ts` is a separate file
Vite's fast refresh (keeping state while you edit a component) only works when a file exports
**only components**. A file exporting a component plus a hook and a context triggers an ESLint
warning (`react-refresh/only-export-components`) and full reloads. So the context and the
`useRealtime` hook live in `context.ts`.

### A hook that fails loudly
`useRealtime()` throws if there is no provider. A missing provider is a programming mistake;
failing at once with a clear message beats `null` errors later.

## What would break if removed
No socket would ever connect, and components couldn't send messages.
