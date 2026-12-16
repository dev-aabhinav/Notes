# `server/src/routes/auth.ts`: the `/api/auth` endpoints

## What this file is for

The HTTP layer for authentication: for each endpoint, pick the rate limiter and guards, validate
the input with Zod, call the auth service, and shape the response (status, JSON, cookie).

**Hostel analogy.** The office counters. Each counter has its own queue limit (rate limiter), some
check your ID card first (requireAuth), some check you came from our hostel (origin check). The
clerk takes your form, checks it's filled in properly (Zod), passes it to the rulebook clerk
(service), and hands back the reply, sometimes with a new renewal slip in a sealed envelope (cookie).

## Concepts first used here

### Cookies and their attributes
A cookie is a small value the server asks the browser to store (`Set-Cookie`) and send back on
matching requests (`Cookie`).

| Attribute | Our value | Effect |
|---|---|---|
| `HttpOnly` | true | `document.cookie` can't see it, so XSS can't steal it |
| `Secure` | true in production | only sent over HTTPS (false in dev: `http://localhost`) |
| `SameSite` | `Lax` | not sent on cross-site POSTs → CSRF protection; still sent on normal top-level navigation |
| `Path` | `/api/auth` | only sent to auth endpoints, not every API call (less exposure, less bandwidth) |
| `Max-Age` | 7 days | matches the refresh token's lifetime |

### HTTP status codes chosen
201 Created (signup), 200 with body, 202 Accepted ("we'll handle it": resend, forgot; also hides
whether the account exists), 204 No Content (logout, reset, delete).

## Block by block

- `cookieOptions`: defined once; used to set **and** clear. A cookie is only deleted if `path` (and
  domain) match the original, hence `clearRefreshCookie` reuses the options minus `maxAge`
  (the `{ maxAge: _maxAge, ...rest }` destructuring drops one property; the rest is spread into `rest`).
- `sendSession(res, session, status)`: puts the refresh token in the cookie and the access token +
  user in the JSON body. The client keeps the access token in memory only.
- Route order of middleware, e.g. `router.post('/refresh', limits.general, sameOrigin, handler)`:
  rate limit first (cheapest, and stops floods early), then origin check, then the handler.

### Endpoint table

| Endpoint | Guards | Handler |
|---|---|---|
| `POST /signup` | emailSend limit | `signupSchema.parse` → `auth.signup` → 201 |
| `POST /verify-email` | codeCheck | → session (cookie + token) |
| `POST /resend-verification` | emailSend | → 202 always |
| `POST /login` | login | → session |
| `POST /refresh` | general, origin | read `req.cookies.huddle_rt` → `auth.refresh` → session; on error clear the cookie and rethrow |
| `POST /logout` | general, origin | revoke if cookie present; clear; 204 (idempotent) |
| `POST /logout-all` | general, requireAuth | revoke all; 204 |
| `POST /forgot-password` | emailSend | → 202 always |
| `POST /reset-password` | codeCheck | → 204, clear cookie |
| `POST /change-password` | login, requireAuth | → new session |
| `GET /me` | general, requireAuth | → `{ user }` |
| `DELETE /account` | login, requireAuth | password in body → 204, clear cookie |

**Idempotent** (logout): doing it twice has the same effect as once, so it always returns 204,
even without a cookie, and the client never gets stuck "unable to log out".

`const token: unknown = req.cookies?.[REFRESH_COOKIE]`: typed `unknown` because cookie values come
from the client; `typeof token !== 'string'` narrows it safely.

## What would break if we removed…

| Part | Effect |
|---|---|
| `httpOnly` | any XSS could read and exfiltrate the refresh token |
| `path` in `clearCookie` | the cookie wouldn't actually be deleted |
| clearing the cookie on refresh failure | the browser keeps sending a dead token on every page load |
| `sameOrigin` on refresh/logout | relies on SameSite alone (older browsers, edge cases) |
