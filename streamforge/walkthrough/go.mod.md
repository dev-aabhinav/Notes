# `go.mod` and `go.sum`

## What they are for
`go.mod` declares the **Go module**: the name all import paths start with, the
Go version, and the third-party dependencies with exact versions. `go.sum`
holds cryptographic checksums of every dependency so a download that was
tampered with fails to build. Both are committed; never edit `go.sum` by hand.

```
module github.com/dev-aabhinav/streamforge

go 1.24.7

require github.com/go-chi/chi/v5 v5.5.0
```
- `module ...`: so `import "github.com/dev-aabhinav/streamforge/pkg/buildinfo"`
  resolves to the local `pkg/buildinfo` folder.
- `go 1.24.7`: minimum Go version. CI reads it (`go-version-file: go.mod`), so
  local and CI use the same version from one source of truth.
- `require`: chi at exactly v5.5.0. Go picks the **minimum version** that
  satisfies everyone (minimal version selection), so builds are reproducible
  without a separate lock file.
- Commands: `go get pkg@version` adds/upgrades; `go mod tidy` adds missing and
  removes unused requirements.

**One module for api, worker and pkg** (ADR 0001). `web/go.mod` exists only to
fence the frontend folder off (see `web/go.mod.md`).

## M1 changes
- **Go version raised from 1.24.7 to 1.26.0.** Current releases of goose,
  go-redis and `golang.org/x/crypto` declare `go 1.26.0`, and Go requires the
  main module to be at least as new as its dependencies. With Go's
  **toolchain** mechanism, an older local Go automatically downloads 1.26 to
  build (that happened in this environment: "downloading go1.26.0").
- New direct dependencies: `jackc/pgx/v5` (Postgres driver and pool),
  `pressly/goose/v3` (migrations), `redis/go-redis/v9`, `golang.org/x/crypto`
  (argon2). `go.sum` also lists modules that goose *could* use (e.g. SQLite
  drivers); they are recorded for verification but not compiled into our
  binaries because we never import them.
- golangci-lint must be built with Go ≥ 1.26 to lint a 1.26 module; the old
  local binary refused, so I built a current one. CI uses `version: latest`.

## M2 changes
New direct dependencies: `aws-sdk-go-v2` (core), `.../credentials` (static
keys), `.../service/s3` (S3 client and presigner) and `smithy-go` (for the
`APIError` interface). The `// indirect` lines below them are packages those
depend on. `go-redis` and `x/crypto` moved from indirect to direct because
`go mod tidy` re-sorted them now that the `api` code imports them directly.

## M4 changes
`golang.org/x/sync` moved from an indirect to a **direct** dependency (it was
already pulled in by another module). The worker uses its `errgroup` package
to upload outputs 8 at a time and stop at the first error. `go mod tidy` made
the change.

## M8 changes
New direct dependencies: `prometheus/client_golang` v1.25.0;
`go.opentelemetry.io/otel` v1.48.0 with its SDK, trace API and the OTLP
HTTP exporter (`semconv` v1.45.0, matching the SDK); `otelhttp` and
`otelaws` v0.73.0 (contrib instrumentation); `github.com/exaring/otelpgx`
v0.14.0; `redis/go-redis/extra/redisotel/v9`. Each is either the official
OpenTelemetry/Prometheus library or the standard instrumentation for a
library we already use.
