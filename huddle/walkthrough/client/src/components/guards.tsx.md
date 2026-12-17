# `client/src/components/guards.tsx`: RequireAuth and GuestOnly

## What it does
Two layout routes that decide, from `auth.status`, whether to show the page.

## Concepts first used here

### `<Navigate>` and `<Outlet>`
`<Navigate to="/login" replace />` redirects while rendering. `replace` swaps the current history
entry instead of adding one, so the Back button doesn't return to the page that just redirected
you (which would redirect again: a loop). `<Outlet />` renders the matched child route.

### Remembering where the user wanted to go
`state={{ from: location.pathname + location.search }}` is attached to the navigation (not the URL).
The login page reads `location.state.from` and goes there after success. Tested:
`/friends` → `/login` → `/friends`.

## Block by block
- `'checking'` → spinner in both guards. Deciding early is the classic bug: a logged-in user reloads,
  the token isn't back yet, and they get thrown to `/login`.
- `RequireAuth`: anonymous → `/login` with `from`; otherwise the page.
- `GuestOnly`: authenticated → `/`; otherwise the login/sign-up page.

## Important
This is **UX, not security**. Anyone can edit JavaScript in their browser and render a protected page.
The protection is on the server: every API route checks the JWT. The guard only avoids showing a
page that would fail.
