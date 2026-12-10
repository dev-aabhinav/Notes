# `web/lib/session.tsx`

## What this file is for (plain English first)
The front desk's guest list: "who is this visitor?" It asks the API once
when the site opens and remembers the answer for every page, so the header
can say "@alice · Log out" and the studio knows whether to show the upload
area.

```mermaid
flowchart LR
    L[app/layout.tsx] --> P[SessionProvider<br/>GET /api/me once]
    P --> H[SiteHeader]
    P --> S[Studio pages]
    P --> W[Watch / channel pages]
    A[AuthForm: login/signup] -- refresh() --> P
    H -- logout() --> P
```

## Concepts introduced here
- **React context**: a value provided once near the top of the tree and
  read by any component below with `useContext`, without passing it
  through every component's props.
- **Three-state value**: `undefined` = still asking, `null` = nobody logged
  in, an object = the user. Collapsing loading into "logged out" would
  flash the "Log in" button for logged-in users on every load.
- **Stale response guard** (`let current = true` + cleanup): if the
  component unmounts before the answer, the answer is ignored.
- **Lint rule `react-hooks/set-state-in-effect`**: calling a state setter
  synchronously in an effect causes an extra render. Here the state is set
  only in the promise callback. (The first version called `refresh()`
  directly in the effect and lint flagged it; `loadMe()` was split out to
  fix it.)
- **Custom hook with a guard**: `useSession()` throws if used outside the
  provider, turning a silent bug into an obvious error.

## Block by block
- `Session` type: `me`, `refresh`, `logout`.
- `loadMe()`: `GET /me`; 401 → `null` quietly; any other error → `null`
  plus a console warning (the API being down should not crash the header).
- `SessionProvider`: holds `me`; `refresh` reloads it (called after login,
  signup, invite redemption); `logout` posts to `/auth/logout` (ignoring
  failure: the cookie may already be gone) and sets `null`; the mount
  effect loads once.
- `useSession()`.

## What would break if removed
Every page would fetch `/api/me` separately, and the header would not
update after login until a full reload (the layout stays mounted between
pages in Next.js).
