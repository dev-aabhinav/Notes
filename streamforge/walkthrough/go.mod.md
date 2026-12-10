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
