# `api/server.go`

## What this file is for
Builds the API's **routing table**: which function handles which URL and
method, and which middleware wraps every request. In M0 there is one route,
`GET /healthz`. Accounts, uploads and videos are added here from M1.

Separating it from `main.go` makes it **testable**: `newRouter()` returns an
`http.Handler`, and a test can call its `ServeHTTP` method directly with a
fake request, with no port, no network and no sleeping.

## Block by block

### Imports
```go
import (
	"encoding/json"
	"net/http"

	"github.com/go-chi/chi/v5"
	"github.com/go-chi/chi/v5/middleware"

	"github.com/dev-aabhinav/streamforge/pkg/buildinfo"
)
```
- `encoding/json`: turns Go structs into JSON and back.
- `github.com/go-chi/chi/v5`: the router (ADR 0003), a third-party module
  recorded in `go.mod`. `/v5` in the path is Go's rule for major versions 2+.
- `middleware`: chi's collection of ready-made middleware.

### `newRouter`
```go
func newRouter() http.Handler {
	r := chi.NewRouter()
	r.Use(middleware.RequestID)
	r.Use(middleware.Recoverer)
	r.Get("/healthz", handleHealthz)
	return r
}
```
- **Go concept: interfaces.** `http.Handler` is an interface: any type with a
  method `ServeHTTP(http.ResponseWriter, *http.Request)` *is* a Handler, with no
  `implements` keyword (Go interfaces are satisfied implicitly). chi's router
  has that method, so we can return it as an `http.Handler` and `main.go` does
  not need to know it is chi. This is also how the queue will work in M3:
  workers will depend on a `Queue` interface, not on Postgres.
- **Middleware** = a function that wraps a handler and runs code before and/or
  after it. Analogy: the security check and the visitor log at the studio door
  that every visitor passes, whatever room they are going to.
  - `RequestID`: puts a unique ID on each request (or keeps the
    `X-Request-Id` header if a proxy already set one). Later, every log line
    for that request includes it, so you can grep one request's story.
  - `Recoverer`: **Go concept: panic.** A panic is Go's crash for programmer
    errors (nil pointer, index out of range). net/http already stops a panic
    from killing the whole server, but it just drops the connection. `Recoverer`
    catches it, logs the stack trace and returns a proper `500` response.
  - Order matters: middleware runs in the order of `Use` calls, outer first.
- `r.Get("/healthz", handleHealthz)`: only `GET` is registered. A `POST` gets
  `405 Method Not Allowed` automatically, an unknown path `404`. Both are tested.
- Note we pass `handleHealthz` itself (a function value), not `handleHealthz()`.
  **Go concept: functions are values.**

### `healthResponse`
```go
type healthResponse struct {
	Status  string `json:"status"`
	Version string `json:"version"`
}
```
- **Go concept: structs** group fields; **struct tags** (the backtick strings)
  are metadata read by libraries. `json:"status"` tells `encoding/json` to use
  the key `status` instead of the Go field name `Status`.
- Fields must be **exported** (capitalised) for `encoding/json` to see them;
  a lower-case field would silently be left out of the JSON.

### `handleHealthz`
```go
func handleHealthz(w http.ResponseWriter, _ *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	_ = json.NewEncoder(w).Encode(healthResponse{Status: "ok", Version: buildinfo.String()})
}
```
- A **liveness check**: "is the process up and serving HTTP?". Docker
  healthchecks and Fly.io call it every few seconds and restart the container
  if it stops answering.
- Deliberately does **not** check the database. If Postgres has a hiccup, we do
  not want the platform to restart every API container (that makes outages
  worse). A separate **readiness** check (`/readyz`) that does touch the
  database is added in M1, used to decide whether to send traffic.
- `_ *http.Request`: `_` is the blank identifier: "I receive this parameter but
  do not use it". The linter would complain about an unused named parameter.
- Headers must be set **before** writing the body: the first write sends the
  status line and headers. *What breaks if you set the header after Encode:*
  it is silently ignored and the client sees `text/plain`.
- No explicit `w.WriteHeader(200)`: the first write implies 200 OK.
- `_ = json.NewEncoder(w).Encode(...)`: the encoder streams JSON straight into
  the response. `_ =` explicitly discards the error, with a comment saying why:
  if writing fails, the client has disconnected and there is no one to tell.
  `errcheck` (a linter) requires that you discard errors visibly, not silently.

## Tests
See `server_test.go.md`: 200 + JSON body, 404 for unknown paths, 405 for POST.

## Critical lines: what breaks if removed
| Line | Consequence |
|---|---|
| `r.Use(middleware.Recoverer)` | A panic drops the connection with no response and no clear log. |
| `Content-Type` header | Clients may not parse the body as JSON. |
| JSON struct tags | Response keys become `Status`/`Version`, breaking any client expecting lower-case. |
