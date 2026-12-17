# `client/src/calls/context.ts`: giving components the call manager

## What this file is for
A React context holding the one call manager, and two hooks: `useCalls()` (the manager's
methods) and `useCallMedia()` (the current local and remote streams).

## Concepts first used here

### `useSyncExternalStore`
React's official way to read data that lives **outside** React and Redux. You give it
`subscribe(listener)` (call me when it changes) and `getSnapshot()` (the current value). React
re-renders the component when the snapshot changes and never shows a torn (half-updated) value.
The call manager's `subscribe`/`getMedia` fit exactly: when a remote stream arrives, `setMedia`
creates a new `media` object and calls the listeners. `getMedia` must return the same object
until something changes, otherwise React would re-render forever; that's why `setMedia` replaces
the object only on change.

### Why a separate file
ESLint's react-refresh rule wants component files to export only components (so Vite's fast
refresh can swap them). Contexts and hooks go in `context.ts` files, as for realtime.

## Block by block
- **`CallContext`**: `createContext<CallManager | null>(null)`; `App.tsx` provides it.
- **`useCalls`**: throws a clear error if used outside the provider.
- **`useCallMedia`**: `useSyncExternalStore(calls.subscribe, calls.getMedia)`.

## What would break if removed
- `useSyncExternalStore`: the video element wouldn't get the remote stream until something else
  happened to re-render it.
