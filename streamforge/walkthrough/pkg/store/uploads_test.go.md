# `pkg/store/uploads_test.go`

## What this file is for
Proves the database rules for uploads against a real Postgres (each test gets
its own fresh database from `storetest.New`).

## Helpers
- `newUser`: creates a user with a channel.
- `newUpload(userID, size)`: a valid `NewUpload`.
- `fakeStart`: a `startStorage` function that returns `"upload-<video id>"`
  without touching storage. This is why `CreateUpload` takes a function: the
  store tests do not need MinIO.
- `roomyQuota`: limits high enough not to interfere.

## Tests and what each proves
| Test | Proves |
|---|---|
| `TestCreateUploadCreatesVideoAndUpload` | video `uploading`, upload `active`, key `originals/<id>/source`, fields stored |
| `TestStorageFailureRollsBack` | if `startStorage` errors, **no video row** remains (rollback) |
| `TestQuotas` | each limit (active, videos, bytes) returns its own error |
| `TestAbandonedUploadsDoNotCountAgainstQuota` | ending an upload frees the quota |
| `TestConcurrentCreatesRespectActiveLimit` | 10 goroutines, limit 1 → exactly 1 succeeds |
| `TestCompleteUploadIsAtomicAndIdempotent` | queued + exactly 1 job; a second complete is refused and adds no job |
| `TestStaleUploadsAndTouch` | stale query boundaries, expired uploads drop out, invalid status refused |

## Go concepts in the concurrency test
```go
var wg sync.WaitGroup
var mu sync.Mutex
for range 10 { wg.Add(1); go func() { defer wg.Done(); ... mu.Lock(); ok++; mu.Unlock() }() }
wg.Wait()
```
- `go func(){...}()` starts a **goroutine**: a lightweight thread managed by Go.
- `sync.WaitGroup`: a counter; `Add(1)` before starting, `Done()` when
  finished, `Wait()` blocks until it is back to zero.
- `sync.Mutex`: only one goroutine at a time may run between `Lock` and
  `Unlock`. Without it, `ok++` from 10 goroutines is a **data race** (two read
  the same value, both write value+1, one increment is lost), and `go test
  -race` would flag it.
- `for range 10` (Go 1.22+): loop 10 times without a variable.
- `t.Errorf` (not `Fatalf`) inside goroutines: `Fatal` must only be called
  from the test's own goroutine.

## Simulating time
`StaleUploads(ctx, time.Now().Add(time.Minute), ...)`: instead of waiting 24
hours, ask "what is stale relative to a minute from now?". Everything is. The
test stays instant and deterministic.
