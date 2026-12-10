# `apps/web/src/auth/AuthProvider.tsx`

## Purpose
Knows who is logged in and shares it with every component (React **context**),
plus `login`, `signup`, `logout`, and the `RequireRole` page guard.

*Clinic analogy:* the visitor badge. The badge itself (session cookie) is kept
by the clinic; the screen just asks "whose badge is this?" (`/api/auth/me`).

## How it works
- On start: `GET /api/auth/me`. 200 → user. **401 = simply not logged in**
  (not logged as an error). `loading` is true until this answers, so pages
  don't flash "please log in" for a logged-in user.
- `login/signup` POST and store the returned user. `logout` POSTs and clears
  the user even if the request fails (the cookie expires anyway).
- `timezone`: the user's own, or `Asia/Kolkata` for visitors.
- `useCallback` / `useMemo`: the context value object only changes when
  something changed, so consumers don't re-render on every provider render.
- `useAuth()` throws if used outside the provider (a programming mistake, caught early).

## The cookie can't be read by JavaScript
`HttpOnly`: an XSS bug can't steal the session. That's why the app asks the
server who it is instead of decoding a token.

## `homeFor(role)`
patient → `/appointments`, doctor → `/doctor`, clinic_admin → `/admin`.

## `RequireRole({ roles, children })`
- loading → spinner; no user → `<Navigate to="/login" state={{ from }}>`
  (login returns you to where you were); wrong role → your own home.
- **This is not security.** It only hides pages. Every API route checks the
  session and role again; a user who edits the JavaScript still gets 401/403.
