# `api/internal/httpapi/httpapi_test.go`

## What it tests and how
End-to-end tests of the HTTP API: a **real server** on a random local port
(`httptest.NewServer`) backed by a real throwaway Postgres database
(`storetest.New`) and real Redis (random key prefix). The client is a normal
`http.Client` with a **cookie jar**, so it behaves like a browser: it stores
`Set-Cookie` and sends the cookie back on later requests.

Why end-to-end rather than calling handlers one by one: the risky parts are
the joins between pieces (middleware order, cookie attributes, rate limiter
keys, SQL constraints surfacing as HTTP codes).

## Helpers
- `newEnv(t, opts)`: builds the server; logs go to `io.Discard` to keep output clean.
- `client(t)`: new browser-like client (empty cookie jar = a different person).
- `do(...)`: send JSON, decode JSON. Sets `Content-Type` on POST/PATCH like a real frontend.
- `signup(...)`: creates a user and fails the test if it is not 201.

## Tests
| Test | Proves |
|---|---|
| `TestSignupLoginLogout` | Email/handle normalisation; the cookie from signup authenticates `/api/me`; logout really kills the session (401 after); login is case-insensitive on email. |
| `TestSessionCookieAttributes` | `HttpOnly`, `Secure` (when enabled), `SameSite=Lax`, 43-char token. |
| `TestSignupValidationAndConflicts` | Table of bad inputs → exact status and error code, including the `Name <email>` form and both 409s. Raises the signup limit, because 7 signups from one IP correctly trip the default limit of 5 (this happened on the first run: the rate limiter caught my own test). |
| `TestLoginFailuresLookTheSame` | Unknown email and wrong password give identical 401 bodies. |
| `TestRequestShapeIsEnforced` | Form post → 415; unknown field, trailing data, array → 400; >64 KiB → 413. |
| `TestForgedOrExpiredCookieIs401` | Made-up cookie → 401 and a `MaxAge<0` cookie telling the browser to delete it. |
| `TestInvitesAndAdmin` | Non-admin 403; admin creates a code (defaults to 7 days); wrong code 400; code works in lower case with spaces; `canUpload` set; redeeming again does not use a slot; revoke 204 then 404. |
| `TestChannels` | Public get (case-insensitive), 404 unknown, anonymous update 401, update trims name, empty name 400. |
| `TestRateLimits` | 3rd signup → 429 with `Retry-After: 60`; 4th login for one email → 429 even with the right password. |
| `TestRateLimiterFailsOpen` | With a limiter that always errors, signup still succeeds. |
| `TestReadyz`, `TestHealthz` | 200 when checks pass, 503 when one fails; version in healthz. Use `httptest.NewRecorder`: no DB needed. |
| `TestClientIP` | No-proxy ignores forged header; 1 and 2 hops pick the right entry; too few entries falls back; IPv6. |

## M2 changes
`testEnv` gained an `objects` field (a `*storage.Client` for a fresh test
bucket from `storagetest.New`), and every server is built with
`New(Deps{...})`. Tests that need storage are skipped without
`TEST_S3_ENDPOINT`; CI sets it.

## M7 changes
- `fakeClock` (a mutex-guarded time you move with `add`): heartbeats
  are credited against server time, so tests move the clock 10 s instead
  of sleeping 10 s.
- `testEnv` gains `views` and `clock`; `newEnv` builds a `views.New`
  counter on the test Redis with a per-test key prefix and the fake clock.

## M8 changes
- `testEnv` gains `metrics *prometheus.Registry`; `newEnv` builds a fresh
  registry, sets `counter.Metrics`, `Metrics: NewMetrics(reg)` and
  `System: &system.Snapshots{Source: st}` (MaxAge 0: every request reads
  fresh numbers, so tests see their own changes at once).
