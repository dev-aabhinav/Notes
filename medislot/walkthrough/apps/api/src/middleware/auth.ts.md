# `apps/api/src/middleware/auth.ts`

## Purpose
- `loadUser`: on every `/api` request, turn a session cookie into
  `res.locals.user` (or leave it empty).
- `requireAuth`: 401 if nobody is logged in.
- `requireRole(...roles)`: 401 if not logged in, 403 if the role isn't allowed.
- `toPublicUser`: DB row → safe API shape (no password hash).

## Block by block
- `declare global { namespace Express { interface Locals { user?: PublicUser } } }`:
  **declaration merging**: adds a typed `user` field to Express's own
  `res.locals` type. Types only; no runtime code. (The eslint comment allows
  the `namespace` keyword here, where Express's types require it.)
- `loadUser` never rejects a request. It only *identifies*. Routes decide
  whether identification is required. A missing or expired session simply means
  "anonymous".
- User is loaded **from Postgres by id** on each request, not from the session.
  Cost: one indexed primary-key lookup per request. Benefit: deleted users and
  role changes take effect on the next request (tested).
- `requireRole` returns a middleware (a function that makes a function): a
  **factory**. `router.use(requireRole('doctor'))` protects every route in that router.
- Throwing inside middleware works because Express 5 forwards it to the error handler.

## 401 vs 403
401 Unauthorized really means "unauthenticated: log in". 403 Forbidden =
"authenticated, not permitted". A patient calling an admin route gets 403.

## Tests
`rbac.test.ts`: anonymous → 401, patient → 403 on doctor route, doctor → 403
on admin route, admin → 200, role change → 403 on next request.
`auth.test.ts`: deleted user → 401.
