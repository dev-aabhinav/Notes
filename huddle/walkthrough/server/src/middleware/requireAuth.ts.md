# `server/src/middleware/requireAuth.ts`: the gate for protected routes

**Hostel analogy.** The gate guard. Show your ID card (`Authorization: Bearer <token>`). He checks
the office stamp (signature) and the expiry time. No card → "log in first" (`AUTH_REQUIRED`). Fake
or expired card → `TOKEN_INVALID`, and you go to the office to renew it (`/api/auth/refresh`).

## Concepts first used here

### Middleware factory
`requireAuth(secret)` *returns* a middleware. The secret is passed once at startup (a closure), not
read from a global, so tests can use a test secret.

### Bearer scheme
`Authorization: Bearer <token>` means "whoever bears this token is authorised"; that's why tokens
must be short-lived and kept away from JavaScript-readable storage.

## Block by block

```ts
const header = req.get('authorization');
if (!header?.startsWith('Bearer ')) throw unauthorized('AUTH_REQUIRED', 'Log in to continue');
```
`req.get` reads a header case-insensitively. Throwing inside synchronous middleware goes straight
to the error handler (Express catches it).

```ts
try { req.userId = verifyAccessToken(header.slice('Bearer '.length), secret); }
catch { throw unauthorized('TOKEN_INVALID', 'Access token is invalid or expired'); }
next();
```
- All verification failures map to one code: the client reacts the same way (refresh once, then
  log out if that fails). Distinguishing "expired" from "forged" would only help attackers.
- No database lookup: stateless check (ADR 0010). Handlers that need the user load it themselves.

`authUserId(req)` returns `req.userId` as a definite `string` (or throws), so handlers don't need `!`.

## Tests

No token → `AUTH_REQUIRED`; expired, wrong secret, `alg: none` → 401 (`auth.login.test.ts`);
change-password without a token → 401.
