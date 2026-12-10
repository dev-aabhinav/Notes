# `api/main.go` (rewritten in M1)

## What changed since M0
M0's file only served `/healthz`. In M1 `main.go` became a small **command
dispatcher** with three commands, and the HTTP code moved to
`api/internal/httpapi`.

```
api                     serve (default)
api migrate             apply migrations and exit
api make-admin <email>  promote a user
```

## `main` and `run`
```go
func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	if err := run(logger, os.Args[1:]); err != nil { logger.Error("fatal", "err", err); os.Exit(1) }
}
```
- `os.Args[1:]`: command-line arguments without the program name.
- **Why a separate `run` that returns an error:** `os.Exit` ends the process
  immediately **without running deferred functions**. If `run` called
  `os.Exit` directly, `defer st.Close()` would be skipped. So `run` only
  returns errors and `main` is the single place that exits.

## Inside `run`
1. `loadConfig(os.Getenv)`: fail fast with every config problem listed.
2. `signal.NotifyContext(...)`: as in M0, cancelled on Ctrl-C/SIGTERM. It is
   created before connecting so even a slow `migrate` can be interrupted.
3. `store.Open`: connect and ping Postgres; `defer st.Close()`.
4. `switch cmd`: `migrate` → `st.Migrate`; `make-admin` → lower-case the email
   and `st.MakeAdmin`; `serve` → `serve(...)`; anything else → error.
   **Why migrations are a separate command:** a deploy runs them once
   (Fly.io's `release_command`) before new servers start. If every server
   migrated on start, several instances would race (the advisory lock makes
   it safe, but one explicit step is clearer to operate).

## `serve`
- Parses `REDIS_URL` and creates the go-redis client (it connects lazily and
  keeps its own pool).
- Builds `httpapi.Options` from defaults + config.
- Readiness checks: `st.Ping` (a **method value**: `st.Ping` is a function bound
  to `st`) and an anonymous function for Redis.
- `httpapi.New(...)` with `ratelimit.New(rdb, "rl:")`.
- `go cleanupSessions(ctx, logger, st)`: background goroutine.
- **Server failure handling, improved over M0:**
  ```go
  errCh := make(chan error, 1)
  go func() { errCh <- srv.ListenAndServe() }()
  select {
  case err := <-errCh: return fmt.Errorf("api server: %w", err)
  case <-ctx.Done():
  }
  ```
  - **Go concept: `select`** waits on several channel operations and runs the
    first one ready.
  - If the server dies by itself (port already in use), we return the error
    instead of waiting forever for a signal. M0 called `os.Exit` inside the
    goroutine, which skipped deferred cleanup.
  - `make(chan error, 1)`: a **buffered** channel of size 1, so the goroutine
    can send its result and exit even if nobody is receiving any more (after a
    shutdown). With an unbuffered channel that goroutine would block forever
    (a goroutine leak).
- Graceful shutdown as in M0: fresh 10-second context, `srv.Shutdown`.

## `cleanupSessions`
```go
ticker := time.NewTicker(time.Hour)
defer ticker.Stop()
for {
	select {
	case <-ctx.Done(): return
	case <-ticker.C: st.DeleteExpiredSessions(ctx) ...
	}
}
```
- `time.Ticker` sends on its channel `C` every hour. `defer ticker.Stop()`
  releases it.
- The `select` exits the loop when the server shuts down.
- With several API instances each runs this; the DELETE is idempotent, so
  duplicates are harmless.

## Verified by hand in M1
`api migrate` twice (second is a no-op), `serve`, signup via curl, `api
make-admin`, create invite, second user redeems → `{"canUpload":true}`, form
post → 415, SIGTERM → "api stopped".

## M2 changes
- Builds the storage client from config and adds a **`storage` readiness
  check** (`objects.Ping`, a `HEAD` on the bucket): `/readyz` now fails if
  storage is unreachable, so a load balancer stops sending traffic to an
  instance that cannot serve uploads.
- Copies the limits and quota from config into `httpapi.Options`.
- Starts the sweeper: `go sweeper.Run(ctx, 15*time.Minute)`. It uses the same
  `ctx` that is cancelled on SIGTERM, so it stops cleanly on shutdown.

## M4 changes
`serve` calls `st.CheckSchema(ctx)` before starting: deploying a new API
before running `api migrate` fails at once with a clear message instead of
failing requests later. `api migrate` itself does not check (its job is to
fix exactly that).

## M5 changes
One line in `serve`: `opts.MediaBaseURL = cfg.MediaBaseURL`. Config is read
and validated in `config.go`; `main` only copies it into the HTTP server's
options, so `httpapi` never reads environment variables itself (and tests can
set any value).

## M7 changes
- Builds the counter: `views.New(rdb, "views:", views.DefaultConfig(), time.Now)`.
- Starts a `views.Flusher` (sink: the store, batch 500, interval
  `VIEW_FLUSH_INTERVAL`) on its own context. On shutdown, after the HTTP
  server stops taking requests, the flusher is stopped and does one final
  flush with a fresh context, so the last few seconds of views are written
  instead of waiting for the next instance.
- Every API instance runs a flusher; `SPOP` hands each pending count to
  exactly one of them, so this is safe with several instances.

## M8 changes
- Logger wrapped with `telemetry.WithTraceIDs`.
- `telemetry.SetupTracing(ctx, "streamforge-api", ...)` and a deferred
  5 s shutdown that flushes spans.
- A registry with the **queue collector** (`system.QueueCollector`, 2 s
  timeout) served on `API_METRICS_ADDR` by `ServeMetrics`.
- `redisotel.InstrumentTracing(rdb)`: Redis commands become spans.
- `counter.Metrics = views.NewMetrics(reg)`.
- `Deps` gets `Metrics: httpapi.NewMetrics(reg)` and `System:
  &system.Snapshots{Source: st, MaxAge: 5 * time.Second}` (5 s: fresh
  enough for the page, at most one set of queries per 5 s per instance).
