# `pkg/buildinfo/buildinfo_test.go`

## Tests
- `TestStringDefaults`: with no linker flags, `String()` is `"dev (unknown)"`.
- `TestStringUsesLinkerValues`: assigns `Version` and `Commit` directly (which
  is exactly what `-ldflags -X` does, just at build time) and checks the output.

```go
oldV, oldC := Version, Commit
t.Cleanup(func() { Version, Commit = oldV, oldC })
```
- **Go concept: multiple assignment** (`a, b = x, y`).
- `t.Cleanup` registers a function to run when the test ends, even if it
  fails. *Why it matters:* package variables are shared by all tests in the
  package. Without restoring them, `TestStringDefaults` would fail whenever it
  happened to run after this test: an order-dependent, flaky test.
