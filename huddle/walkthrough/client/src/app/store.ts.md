# `client/src/app/store.ts`: the Redux store

## What this file is for
Builds the single Redux store: the `auth` and `theme` slices, the RTK Query cache, and a
listener that applies the theme to the page.

## Concepts first used here

### Redux store, actions, reducers (the in/out register)
Hostel analogy: the **warden's register**. Nobody edits it directly. You hand the warden a slip
("Asha checked out", an **action**), and the warden writes the new line by fixed rules
(the **reducer**). Anyone can read the register (`useAppSelector`). Because every change is a slip,
Redux DevTools can show the full history, which is why the brief picked Redux for socket-driven
state later.

### `configureStore`
RTK's setup function: combines reducers, adds sensible default middleware (immutability and
serializability checks in development) and DevTools support.

### Middleware
Functions that see every action between `dispatch` and the reducer. `api.middleware` does RTK
Query's work (cache lifetimes, refetching on invalidation). Order matters a little: `prepend` puts
the theme listener before the defaults.

### Listener middleware (side effects outside reducers)
Reducers must be **pure**: same input → same output, no touching the DOM or `localStorage`. So
"when `themeToggled` happens, change `<html class>` and save it" lives in a listener, which runs
**after** the reducer has updated state.

### Store factory
`makeStore()` instead of one exported store: every test gets a fresh, empty store, so tests can't
leak state into each other.

## Block by block
- `createThemeListener`: listens for `themeToggled`, reads the new theme from state, calls
  `applyTheme`.
- `reducer`: `auth`, `theme`, and `[api.reducerPath]: api.reducer` (`state.api`).
- Types: `RootState`, `AppDispatch` derived from the store itself, so they never drift.

*Remove `api.middleware` and:* queries fetch once but never refetch on invalidation and never expire.

## Updated in M5
Adds `chat: chatSlice.reducer` (connection, presence, typing, outbox).

## Updated in M6

Adds the `call` reducer (`features/call/callSlice.ts`).
