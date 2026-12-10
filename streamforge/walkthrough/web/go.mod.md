# `web/go.mod`

Not Go code. Its only job: **fence `web/` off from the root Go module.**

The problem it solves (found in M0): `go test ./...` walked into
`web/node_modules`, where the npm package `flatted` ships a `.go` file, and
tried to build it as part of StreamForge. Go treats any directory with its own
`go.mod` as a separate module and skips it in `./...` patterns. So this tiny
file makes `go build ./...`, `go vet ./...` and `go test ./...` ignore the
whole frontend.

*If removed:* Go commands start compiling random Go files from npm packages,
and their results depend on what happens to be installed in `node_modules`.
