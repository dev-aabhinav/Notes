# `pkg/buildinfo/buildinfo.go`

## What this file is for
Tells every binary **which code it is running**: a version tag and a git
commit. Both the API (`/healthz`) and the worker (startup log) report it.
Why it matters: after a deploy, `curl /healthz` proves the new code is live,
and a bug report with a commit hash points to the exact source.

It lives in `pkg/` because both binaries import it: `pkg/` is for shared Go
packages (ADR 0001).

## Block by block

```go
package buildinfo

var Version = "dev"
var Commit = "unknown"
```
- **`var`, not `const`**, on purpose. The Go linker can overwrite package-level
  string variables at build time:
  ```
  go build -ldflags "-X github.com/dev-aabhinav/streamforge/pkg/buildinfo.Version=v0.1.0 \
                     -X github.com/dev-aabhinav/streamforge/pkg/buildinfo.Commit=$(git rev-parse --short HEAD)" ./api
  ```
  `-ldflags` passes flags to the linker; `-X path.Name=value` sets a string
  variable. Constants are inlined by the compiler, so `-X` cannot change them.
  *What breaks if you make them `const`:* the build still succeeds, but the
  version is always "dev", silently.
- The defaults make a local build obvious: `dev (unknown)`.
- The Dockerfiles in M11 pass these flags with the git tag and commit.

```go
func String() string {
	return Version + " (" + Commit + ")"
}
```
- Exported (capital S) so other packages can call `buildinfo.String()`.
- Plain string concatenation; `fmt.Sprintf` would work too but pulls in
  formatting for no benefit.

## Tests
`buildinfo_test.go`: defaults, and values overwritten as `-X` would.
