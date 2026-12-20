# `pkg/store/storetest/storetest.go`

## What this file is for
A test helper: `storetest.New(t)` returns a `*store.Store` connected to a
**brand-new, empty, fully migrated database** that is dropped when the test
ends. Used by the store tests and the HTTP API tests.

## Why real Postgres, not a mock
The behaviours worth testing are Postgres behaviours: unique violations,
CHECK constraints, row locks under concurrency, `expires_at > now()`. A mock
would only replay what I believe Postgres does.

## Why a new database per test
- **Isolation:** no test sees another's rows, so tests can run in any order
  and in parallel.
- Creating a database is fast (tens of ms); the whole store suite takes ~3 s.

## Block by block
- `t.Helper()`: marks this as a helper, so a failure is reported at the line
  in the *test* that called it.
- `os.Getenv("TEST_DATABASE_URL")` empty → `t.Skipf(...)`: tests skip with a
  clear message on a machine without Postgres. CI always sets the variable, so
  CI never silently skips (in M1 I counted: 51 test cases passed, 0 skipped).
- `admin.Exec(ctx, "CREATE DATABASE "+name)`: SQL **identifiers** (table or
  database names) cannot be `$1` parameters; only values can. Concatenation is
  safe here only because `name` is our own `sf_test_` + random hex, never input.
- `u.Path = "/" + name`: same server and credentials, different database.
- `t.Cleanup(...)`: runs after the test and all its subtests, pass or fail.
  `DROP DATABASE ... WITH (FORCE)` (Postgres 13+) terminates any connection
  still open (e.g. a goroutine that has not finished), so the drop never hangs.
- Cleanup errors are only logged (`t.Logf`): a failed cleanup should not hide
  the real test result.

## M3 changes: `NewWithURL`
Returns the test database's URL as well as the store. The kill -9 runner
test starts a **second process** that must connect to the same throwaway
database. `New` now just calls `NewWithURL` and drops the URL.

## M9 changes
`New`, `NewWithURL` and `randomHex` take `testing.TB` instead of
`*testing.T`. `testing.TB` is the interface that both `*testing.T` and
`*testing.B` satisfy (`Helper`, `Fatal`, `Cleanup`, ...), so benchmarks
(`BenchmarkQueueThroughput`) get a fresh database the same way tests do.
