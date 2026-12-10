# `api/server_test.go`

## What this file is for
Unit tests for the router and `envOr`. Run with `go test ./api` (or
`go test -race ./...` for everything, as CI does).

## Go testing basics (first appearance)
- Test files end in `_test.go` and are only compiled by `go test`, never into
  the real binary.
- A test is `func TestXxx(t *testing.T)`. `go test` finds and runs them all.
- `t.Fatalf(...)` marks the test failed and stops it; `t.Errorf` marks failed
  but continues. There is no assertion library: plain `if` + `t.Fatalf` is
  idiomatic Go and easy to read.
- The test is in `package main`, the same package as the code, so it can call
  unexported functions like `newRouter` and `envOr`.

## Tests

### `TestHealthz`
```go
rec := httptest.NewRecorder()
req := httptest.NewRequest(http.MethodGet, "/healthz", nil)
newRouter().ServeHTTP(rec, req)
```
- `httptest.NewRecorder` is a fake `ResponseWriter` that records the status,
  headers and body in memory. `httptest.NewRequest` builds a request without a
  network. Calling `ServeHTTP` directly runs the full router and middleware
  in microseconds; deterministic, no ports, no flakiness.
- Checks: status 200, `Content-Type: application/json`, body parses as JSON
  into `healthResponse`, `status == "ok"` and a non-empty version.
- `&body` passes a pointer so `json.Unmarshal` can fill the struct.
- `%+v` prints a struct with field names; handy in failure messages.

### `TestUnknownRouteIs404` and `TestHealthzRejectsPost`
Guard chi's routing behaviour: an unknown path is 404, the wrong method is 405.
If someone later registers `/healthz` with `r.HandleFunc` (all methods), the
405 test fails and tells them.

### `TestEnvOr`
```go
t.Setenv("SF_TEST_KEY", "")
```
- `t.Setenv` sets an environment variable **for this test only** and restores
  it afterwards. It also forbids `t.Parallel()` in the same test, because the
  environment is global to the process.
- Covers both edge cases: empty value falls back; set value wins.

## What is not covered (on purpose)
`main()` itself (signals, real ports). It is glue around standard-library
calls and was verified manually; testing it would need a subprocess and sleeps.
