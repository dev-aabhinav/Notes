# `api/internal/httpapi/middleware.go`

## What this file is for
Code that wraps handlers: request logging, the JSON content-type rule,
authentication, the admin check, client-IP detection and rate limiting.

**Go middleware pattern (first appearance):**
```go
func mw(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// before
		next.ServeHTTP(w, r)
		// after
	})
}
```
`http.HandlerFunc` is a type conversion that turns an ordinary function into an
`http.Handler`. Not calling `next.ServeHTTP` = stop the request here.

## Context keys
```go
type ctxKey struct{}
func userFrom(ctx context.Context) store.User { u, _ := ctx.Value(ctxKey{}).(store.User); return u }
```
- `requireUser` stores the user in the request's **context**; handlers read it
  with `userFrom`.
- Using a private empty struct type as the key means no other package can
  collide with or overwrite it (string keys can collide).
- `.(store.User)` is a **type assertion**: "this `any` value is a store.User".
  The two-value form (`u, ok :=`) returns the zero User instead of panicking if
  it is missing.

## `logRequests`
One JSON line per request: method, **path without query string** (query
strings sometimes carry tokens and must not end up in logs), status, bytes,
duration, client IP, request ID. `middleware.NewWrapResponseWriter` wraps the
writer so we can read back the status the handler wrote.

## `requireJSONBody`: CSRF defence in depth
POST/PUT/PATCH must be `Content-Type: application/json`, else 415.
**CSRF** (cross-site request forgery): a hostile page makes your browser send
a request to our site, and the browser attaches your cookie. Two layers stop it:
1. `SameSite=Lax` cookie: browsers do not attach it to cross-site POSTs.
2. This rule: an HTML form can only send form-encoded, multipart or text/plain.
   A cross-site `fetch` with JSON triggers a **CORS preflight** (the browser asks
   our API for permission first), and our API never grants it (no CORS
   headers at all, ADR 0021).
`mime.ParseMediaType` handles `application/json; charset=utf-8` correctly.

## `requireUser`
1. Read the `sf_session` cookie; missing → 401.
2. `store.UserBySession(auth.HashToken(cookie))`: hash the cookie and look it up.
3. Not found or expired → clear the cookie (tells the browser to delete it) and 401.
4. Database error → 500.
5. Found → put the user in the context, call the next handler with
   `r.WithContext(ctx)` (requests are immutable; `WithContext` makes a copy).

Lookup happens only on routes that need a user, so anonymous traffic (channel
pages) costs no session query.

## `requireAdmin`
Runs after `requireUser`; non-admins get 403. **401 vs 403:** 401 = "we don't
know who you are", 403 = "we know, and you may not".

## `clientIP`: who is really calling?
Needed for per-IP rate limits. Behind proxies (Next.js on Vercel, Fly.io's
edge), the TCP peer is the proxy, and each proxy appends the address it saw to
`X-Forwarded-For`. The **leftmost** entries come from the client and can be
forged; entries added by our own proxies are on the **right**.
```
client 1.2.3.4 sends:  X-Forwarded-For: 6.6.6.6   (forged)
our proxy appends:     X-Forwarded-For: 6.6.6.6, 1.2.3.4
TRUSTED_PROXY_HOPS=1:  take 1st from the right -> 1.2.3.4
```
- hops = 0 (local, no proxy): ignore the header entirely, use `RemoteAddr`.
- Fewer entries than hops: misconfiguration or a request bypassing the proxy →
  fall back to `RemoteAddr`.
- `net.SplitHostPort` handles IPv6 (`[2001:db8::1]:443`).
- *If we naively trusted the leftmost entry:* an attacker would send a new fake
  IP with every request and never hit the rate limit.

## `allow`
Calls the limiter. On 429 it sets `Retry-After` (seconds) so clients know when
to retry. **Fails open** on Redis errors (logs a warning): a Redis outage should
not lock everyone out of the demo, and argon2id still makes each guess slow.
For a bank I would fail closed. Tested by `TestRateLimiterFailsOpen`.

## M2 changes: `requireUploader`
Runs after `requireUser` (it reads the user that middleware stored in the
context). If `CanUpload` is false → `403 invite_required`. `403`, not `401`:
the user **is** logged in, they just lack permission. Admins have
`can_upload` set by `make-admin`.

## M5 changes

### `errNoSession` and `sessionUser`
The cookie-to-user lookup used to live inside `requireUser`. The watch
endpoint needs the same lookup but **optional**: no session is normal
there. So it was extracted:
- `sessionUser(w, r)` returns the user, or `errNoSession` when there is no
  cookie or it names an unknown/expired session (and then it clears the
  cookie so the browser stops sending it), or a real error (database down).
- `requireUser` now calls it: `errNoSession` → 401, other errors → 500.

Why a **sentinel error** (`var errNoSession = errors.New(...)`) and
`errors.Is`: callers must tell "nobody is logged in" (fine for public
routes) from "we couldn't check" (a 500). Collapsing both into "anonymous"
would hide outages.

Small behaviour change: an expired cookie on a protected route now gets
the same 401 message ("log in first") as no cookie at all.

What would break if removed: the watch handler would duplicate the session
logic, and the two copies would drift (one clears stale cookies, one doesn't).

## M8 changes
- `logRequests` moved out: its job (one log line per request) is now part
  of `observeRequests` in `observe.go`, which also records metrics and
  names the span. The `time` import went with it.
