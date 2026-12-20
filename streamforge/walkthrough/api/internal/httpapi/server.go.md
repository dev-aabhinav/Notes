# `api/internal/httpapi/server.go`

## What this file is for
Defines the `Server` (the API's dependencies bundled together), its options,
and the **routing table**. In the analogy, this is the front desk's floor plan:
which door leads where, and which doors need a staff badge.

## Block by block

### `Limiter` interface
```go
type Limiter interface {
	Allow(ctx context.Context, key string, limit int64, window time.Duration) (bool, error)
}
```
The handlers need "something that can say allow or refuse", not Redis in
particular. `ratelimit.Limiter` satisfies this implicitly. Payoff in tests:
`failingLimiter` (always errors) proves the API **fails open** when Redis is
down, without stopping Redis. **Accept interfaces, return structs** is the Go
idiom at work.

### `Limit`, `Options`, `DefaultOptions`
- All tunables in one struct, filled from config in `main.go`. Tests override
  single fields (e.g. a signup limit of 2) to test behaviour quickly.
- Defaults: sessions last 30 days; signup 5 per hour per IP; login 20 per minute
  per IP and 10 per 15 minutes per email. The per-email limit matters because a
  botnet can spread guesses across many IPs but must still target one account.

### `ReadyCheck`
A named function `func(context.Context) error`. `main.go` passes checks for
Postgres and Redis; tests pass fakes. **Go concept: functions as struct fields.**

### `Server` and `New`
Handlers are **methods** on `*Server`, so they reach dependencies as `s.store`,
`s.log`, never through global variables. That is **dependency injection**
without a framework: tests build a Server with a test database.

### `Routes`
```go
r.Use(middleware.RequestID)
r.Use(s.logRequests)
r.Use(middleware.Recoverer)
r.Get("/healthz", ...); r.Get("/readyz", ...)
r.Route("/api", func(r chi.Router) {
	r.Use(requireJSONBody)
	r.Post("/auth/signup", ...) ...
	r.Group(func(r chi.Router) {
		r.Use(s.requireUser)
		...
		r.Route("/admin", func(r chi.Router) { r.Use(requireAdmin); ... })
	})
})
```
- **Middleware order** (outermost first): RequestID (so logs have an ID) →
  logRequests (measures everything inside, including panics turned into 500s)
  → Recoverer.
- `r.Route("/api", ...)`: a sub-router for paths under `/api`.
- `r.Group(...)`: same path prefix, extra middleware. Every route inside needs a
  logged-in user; every route inside `/admin` also needs an admin. **Security
  by structure:** a new admin route added inside the group cannot forget the
  checks.
- Probes are outside `/api`: the Next.js proxy only forwards `/api/*`, so
  `/readyz` (which reveals dependency status) is not exposed publicly through
  the web app.
- `/channels/me` (PATCH) vs `/channels/{handle}` (GET): no clash, different
  methods, and `me` is too short to be a valid handle anyway.

## M2 changes
- **`ObjectStore` interface**: the six storage operations the upload handlers
  need. `*storage.Client` satisfies it. Declaring the interface where it is
  **used** (here) rather than where it is implemented is idiomatic Go, and
  lets tests substitute a fake if ever needed.
- **`Options` gained** `UploadLimits` (1 GiB, 600 s), `UploadQuota` (2 active,
  10 videos, 5 GiB) and `PartURLTTL` (15 minutes: long enough for one 8 MiB
  part on a slow connection, short enough that a leaked URL soon dies).
  `main.go` overrides limits and quota from environment variables.
- **`Deps` struct and `New(d Deps)`**: `New` had six positional parameters and
  was about to get a seventh. One struct with named fields
  (`httpapi.New(httpapi.Deps{Store: st, Objects: objects, ...})`) reads
  clearly at the call site and adding a dependency does not change every
  caller. A common Go refactor once parameter lists grow.
- **Routes**: `r.Route("/uploads", ...)` creates a sub-router mounted at
  `/api/uploads`, inside the `requireUser` group, with `requireUploader` as
  its middleware. So every upload route is behind both checks, and a new
  upload route cannot accidentally skip them.

## M5 changes
- `Options.MediaBaseURL`: the media origin (CDN) with no trailing slash,
  used by `playbackFor` to build absolute URLs.
- Route `GET /api/videos/{videoID}` → `handleGetVideo`, in the **public**
  group (no `requireUser`): anonymous viewers must be able to watch. The
  handler itself recognises the owner when a session is present.

What would break if removed: putting the route in the authenticated group
would make every public video require a login.

## M6 changes
New routes:
- Public: `GET /videos` (home feed), `GET /videos/{videoID}/related`.
- In the `requireUser` group: `GET /me/videos`,
  `GET /videos/{videoID}/pipeline`, `PATCH /videos/{videoID}`. Login is
  checked by the group; ownership inside each handler (404 if not yours).

Note `GET /videos/{videoID}` (public, M5) and `PATCH /videos/{videoID}`
(owner) share a path with different methods and different middleware.

## M7 changes
- Imports `views`. `Options` gains `WatchStartLimit` (default 60 per
  minute per IP) and `ViewFlushInterval` (default 10 s, reported to the
  dashboard). `Deps` and `Server` gain `Views *views.Counter`.
- New public routes: `GET /videos/trending`,
  `POST /videos/{videoID}/watch-sessions`,
  `POST /videos/{videoID}/watch-sessions/{sessionID}/heartbeats`.
  Heartbeats are public on purpose: anonymous viewers count too; the
  session-to-viewer binding and the credit cap stop abuse.
- New routes behind `requireUser`: `GET /me/analytics`,
  `GET /videos/{videoID}/analytics` (owner check in the handler).
- `/videos/trending` is registered before `/videos/{videoID}`; chi would
  match it either way (static segments win), but reading top-down matches
  how it routes.

## M8 changes
- Middleware: `RequestID`, then **`traceRequests`** (otelhttp, outermost
  of ours so the span covers everything below), then **`observeRequests`**
  (replaces `logRequests`: log line, metrics, span name), then `Recoverer`.
- `Deps` and `Server` gain `Metrics` and `System`.
- New public route `GET /api/system` (`handleSystem`).

## M9 changes
- `Options.TrendingCacheTTL` (default 30 s in `DefaultOptions`; 0 turns the
  cache off) with a comment on why 30 s is invisible: Trending ranks by day
  and its counts arrive every 10 s anyway.
- `Server` has a `trending *trendingCache` field, built in `New` from the
  option. One cache per `Server`, so one per API process.
