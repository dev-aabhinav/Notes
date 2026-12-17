# `client/src/api/authApi.ts`: account endpoints

## What this file is for
Injects every `/api/auth/*` endpoint into the shared `api` and exports the generated hooks
(`useLoginMutation` etc.) that the auth pages and settings use.

## Concepts first used here

### `onQueryStarted` + `queryFulfilled`
A lifecycle hook that runs when the request **starts**. `await queryFulfilled` waits for the
result (it throws on error). It's where side effects go: storing the session, clearing caches,
optimistic updates.

### Generated hooks
`build.mutation<Result, Arg>` → RTK Query generates `useXMutation()`, which returns
`[trigger, { isLoading, error, data }]`. Calling `trigger(arg).unwrap()` gives a normal promise
that rejects with the error, handy in submit handlers.

## Block by block
- `storeSession`: shared `onQueryStarted` for login, verify-email and change-password: all three
  return `{ accessToken, user }`. On success it dispatches `sessionStarted`. Errors are swallowed
  here because the page shows them from the mutation's `error`.
- `changePassword` stores a session too: the server revokes every other session and hands this tab
  a fresh one.
- `logout`: `await queryFulfilled.catch(() => undefined)` → logs out locally **even if the request
  fails** (offline). Then `api.util.resetApiState()` wipes the whole cache, so the next person on
  this browser can't see the previous user's feed for a split second.
- `logoutAll` / `deleteAccount`: same cleanup, but only after success (if deleting fails, you're
  still logged in and see the error).
- `me`: a query with tag `Me`; syncs the latest account into the auth slice.

*Remove `resetApiState` and:* log out → log in as someone else → the old feed flashes from the
cache before the new one loads.
