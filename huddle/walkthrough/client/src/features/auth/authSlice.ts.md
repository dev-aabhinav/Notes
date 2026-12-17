# `client/src/features/auth/authSlice.ts`: the login session in memory

## What this file is for
Holds who is logged in, the access token, and whether we're still checking. Four actions change it.

## Concepts first used here

### `createSlice` and Immer
`createSlice` generates action creators and a reducer from one object. Inside a reducer you write
`state.status = 'authenticated'` as if mutating; **Immer** records the changes on a draft and produces
a new immutable object. Redux needs immutability so React can compare old and new state cheaply.

### Three statuses, not a boolean
`'checking'` exists because after a reload the token is gone from memory, and we don't yet know if
the refresh cookie is valid. With a boolean `loggedIn = false` the app would redirect a logged-in
user to `/login` on every reload, then bounce back. With `'checking'`, `RequireAuth` shows a spinner
until `SessionBootstrap` gets an answer.

```mermaid
stateDiagram-v2
    [*] --> checking: page load
    checking --> authenticated: refresh OK
    checking --> anonymous: refresh 401 / offline
    anonymous --> authenticated: login / verify email
    authenticated --> authenticated: tokenRefreshed (every ~15 min)
    authenticated --> anonymous: logout / refresh failed
```

## Block by block
- `sessionStarted` (login/verify/change password) and `tokenRefreshed` (refresh) do the same thing
  today. Separate names keep the action log readable ("did they log in, or did a token renew?").
- `accountUpdated`: after editing the profile or avatar, the header avatar/name updates.
- `loggedOut`: clears everything.

*Store the token in `localStorage` instead and:* any XSS can read it and use it from anywhere for up
to 15 minutes (ADR 0011).
