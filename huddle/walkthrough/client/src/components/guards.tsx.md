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

## Updated in M8: "Waking up the server…"

- Problem: the free API host sleeps after 15 quiet minutes and takes up to a minute to wake.
  The first page load would show a spinner for a minute and look broken.
- `WAKING_UP_AFTER_MS = 3_000` and `SessionCheck`: shows the spinner; if the session check is still
  running after 3 s, adds the text "Waking up the server… Huddle runs on a free host that sleeps
  after 15 minutes without visitors. This can take up to a minute."
- Implemented with `useEffect` + `setTimeout`, and the cleanup `clearTimeout` so the timer doesn't
  fire after the component is gone (React would warn about setting state on an unmounted component;
  it is also just a leak).
- `RequireAuth` and `GuestOnly` both render `<SessionCheck />` while `status === 'checking'`, so
  the message appears whichever page you land on.
- Test (`guards.test.tsx`): Vitest **fake timers** (`vi.useFakeTimers()`, `vi.advanceTimersByTime`)
  — the test jumps the clock 3 s ahead instead of really waiting, and checks the text is absent
  before and present after.
- Hostel analogy: if the office clerk doesn't answer the bell within a few seconds, a sign says
  "the clerk is asleep, he's coming", instead of leaving you staring at a closed window.
