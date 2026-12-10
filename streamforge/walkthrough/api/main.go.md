# `api/main.go`

## What this file is for
The entry point of the API server: the program that starts when you run
`go run ./api`. In the film-studio analogy, the API is the **studio front
desk**: it does not edit film itself, it takes requests, hands out permission
slips (presigned URLs, later), and puts cards on the to-do board (jobs).

In M0 it only does three things:
1. start an HTTP server on port 8080 (or `API_PORT`),
2. log in JSON,
3. shut down gracefully when told to stop.

Where it sits:
```mermaid
flowchart LR
    main[main.go: start, config, shutdown] --> router[server.go: newRouter]
    router --> healthz[handleHealthz]
```
The split is deliberate: `main.go` deals with the outside world (ports,
signals, environment), `server.go` with HTTP logic, so tests can exercise
`server.go` without starting a real server.

## Block by block

### Package comment and `package main`
```go
// Command api is the StreamForge HTTP API server.
package main
```
- **Go concept: packages.** Every Go file starts with `package X`. Files in the
  same folder share one package and can use each other's names freely
  (that is why `main.go` can call `newRouter()` from `server.go` with no import).
- **`package main` is special:** it produces an executable, and Go runs its
  `func main()` at start. Any other package name produces a library.
- The comment right above `package` is the package documentation that `go doc`
  shows. "Command api ..." is the Go convention for describing a program.

### Imports
```go
import (
	"context"
	"errors"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/dev-aabhinav/streamforge/pkg/buildinfo"
)
```
- Standard library packages first, then our own, separated by a blank line
  (`gofmt`/`goimports` convention).
- Go refuses to compile if an import is unused. That keeps files honest.
- `github.com/dev-aabhinav/streamforge/pkg/buildinfo`: the import path is the
  module name from `go.mod` + the folder. It is our own code, not downloaded.

### Logger
```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
```
- **`:=`** declares a variable and infers its type (here `*slog.Logger`).
- **`log/slog`** is Go's structured logging package (since Go 1.21). Instead of
  a sentence like `api listening on :8080`, each line is a JSON object:
  `{"time":"...","level":"INFO","msg":"api listening","addr":":8080"}`.
  Why: tools (Grafana Loki, `jq`) can filter by `addr` or `level` without
  regexes. This is the "structured logs" part of the observability plan (ADR 0014).
- Writes to **stdout**: containers are expected to log to stdout and let the
  platform (Docker, Fly.io) collect it. Never to files inside a container.
- `nil` means default options (INFO level and above).

### Address and server
```go
addr := ":" + envOr("API_PORT", "8080")
srv := &http.Server{
	Addr:    addr,
	Handler: newRouter(),
	ReadHeaderTimeout: 5 * time.Second,
}
```
- `":8080"` means "port 8080 on every network interface".
- `envOr` (bottom of the file) reads configuration from environment variables.
  **Twelve-factor principle**: config in the environment, so the same binary
  runs locally and in production with different settings.
- **`&http.Server{...}`**: a *struct literal* with named fields; `&` takes its
  address so `srv` is a pointer (`*http.Server`). `Shutdown` later needs to act
  on the same server object, so we keep a pointer to it.
- `Handler: newRouter()`: every incoming request is passed to the router from
  `server.go`.
- **`ReadHeaderTimeout`** is the critical security line. *What breaks without
  it:* a client could open thousands of connections and send header bytes very
  slowly; each connection stays open forever and the server runs out of
  resources (the **Slowloris** attack). `golangci-lint` (the `gosec` rules)
  flags servers without it. `5 * time.Second`: `time.Duration` is an integer
  count of nanoseconds, and `time.Second` is a constant, so multiplying works.

### Signal handling
```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()
```
- **Go concept: `context.Context`.** A value you pass around that carries a
  "please stop" signal (and deadlines). Anything watching `ctx.Done()` learns
  when it is cancelled. It is how Go programs cancel work cleanly; we will use it
  everywhere (database calls, FFmpeg processes).
- **Signals:** the operating system tells a process to stop with a signal.
  `SIGINT` (= `os.Interrupt`) is Ctrl-C; `SIGTERM` is what Docker, Kubernetes
  and Fly.io send before stopping a container. If ignored, they follow up
  with `SIGKILL` after a grace period (10 s on Docker), which cannot be caught.
- `NotifyContext` returns a context that is cancelled when either signal arrives.
- **Go concept: multiple return values.** `ctx, stop :=` receives two values.
- **Go concept: `defer`.** `defer stop()` runs `stop()` when `main` returns,
  whatever path it takes. It releases the signal subscription.

### Starting the server in a goroutine
```go
go func() {
	logger.Info("api listening", "addr", addr, "version", buildinfo.String())
	if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		logger.Error("api server failed", "err", err)
		os.Exit(1)
	}
}()
```
- **Go concept: goroutines.** `go f()` runs `f` concurrently, like a very cheap
  thread (a few KB of memory; you can have hundreds of thousands).
  `ListenAndServe` blocks forever, so we run it on its own goroutine and let
  `main` wait for the signal instead.
- `func() { ... }()` is an anonymous function that is defined and called at once.
- `logger.Info("msg", "key", value, ...)`: slog takes alternating key/value pairs.
- **Go concept: `if x := ...; cond`.** Declares `err` scoped to the `if`.
- **Go concept: errors are values.** Functions return an `error` (nil = success)
  instead of throwing exceptions. You must check it.
- `errors.Is(err, http.ErrServerClosed)`: after `Shutdown`, `ListenAndServe`
  returns this specific error. It is the **normal** way it ends, so we do not
  treat it as a failure. *What breaks without that check:* every clean
  shutdown would log an error and exit with code 1, and a deploy would look
  like a crash.
- A real failure (e.g. port 8080 already in use) logs and exits with status 1,
  so Docker/Fly.io see that the process failed.

### Waiting and graceful shutdown
```go
<-ctx.Done()
...
shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err := srv.Shutdown(shutdownCtx); err != nil { ... os.Exit(1) }
```
- **Go concept: channels.** `ctx.Done()` returns a channel; `<-ch` waits until
  something is sent or the channel is closed. Here: "block until a stop
  signal arrives".
- **Graceful shutdown:** `Shutdown` stops accepting new connections and waits
  for in-flight requests to finish. Analogy: the front desk locks the door but
  finishes serving the people already inside.
- `WithTimeout(..., 10s)`: but we do not wait forever. After 10 s `Shutdown`
  gives up and returns an error. 10 s matches Docker's default grace period.
- Note it uses a **fresh** `context.Background()`, not `ctx`. *What breaks if
  you pass `ctx`:* `ctx` is already cancelled (that is why we got here), so
  `Shutdown` would return immediately and cut off every in-flight request.
- `defer cancel()`: contexts with timeouts hold a timer; always release it.

### `envOr`
```go
func envOr(key, fallback string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return fallback
}
```
- **Go concept: function signatures.** `key, fallback string` means both
  parameters are strings; the final `string` is the return type.
- `os.Getenv` returns `""` both when the variable is missing and when it is set
  to empty. We treat both as "use the default", which is what you want for
  config like a port. (Use `os.LookupEnv` when you must tell them apart.)
- Lower-case name = **unexported**: only visible inside `package main`. In Go,
  capitalisation is the visibility rule (`Version` exported, `envOr` private).

## Edge cases and tests
- `envOr` empty vs set: `TestEnvOr` in `server_test.go`.
- Graceful shutdown was checked by hand in M0: start the binary, `kill -TERM`,
  see "shutting down" then "api stopped" with exit code 0. It is not unit-tested
  because it involves OS signals; the logic is the standard library's.

## Critical lines: what breaks if removed
| Line | Consequence |
|---|---|
| `ReadHeaderTimeout` | Slowloris attacks can exhaust connections. |
| `errors.Is(err, http.ErrServerClosed)` | Every normal shutdown looks like a crash (exit 1). |
| `srv.Shutdown(shutdownCtx)` | Deploys cut off requests mid-flight; uploads' `complete` calls could be lost. |
| `signal.NotifyContext(... SIGTERM)` | Docker's stop signal would kill the process instantly with no cleanup. |
