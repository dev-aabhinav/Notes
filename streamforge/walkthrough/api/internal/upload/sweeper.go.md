# `api/internal/upload/sweeper.go`

## What this file is for (plain English first)
People start uploads and walk away (closed the laptop, lost interest). Their
parts still sit in storage (and are billed) and the upload still holds one of
their two "active upload" slots. The sweeper finds uploads with no activity
for 24 hours and cancels them.

Film-studio picture: the night guard at the vault, checking for half-finished
deliveries nobody has touched all day and clearing the shelf.

## `Aborter` interface
```go
type Aborter interface {
    AbortMultipartUpload(ctx context.Context, key, uploadID string) error
}
```
**Go concept: small interfaces.** The sweeper only needs one storage method,
so it asks for exactly that. `*storage.Client` satisfies it automatically
(Go interfaces are implicit: no `implements` keyword). Tests pass a
`failingAborter` that always errors, to check the failure path without
breaking a real MinIO. "Accept interfaces, return structs" is a common Go
guideline.

## `Sweeper` struct
Store, Storage, `StaleAfter` (24 h from config), a logger.

## `SweepOnce`
```
loop:
  stale := 100 oldest active uploads idle since now - StaleAfter
  if none: done
  for each: abort in storage, then mark expired in the database
```
- **Batches of 100**: a backlog of 50,000 abandoned uploads would otherwise be
  loaded into memory at once.
- **Storage first, then the database.** If storage is down, we return the
  error and the row stays `active`, so the next sweep retries. The other
  order could mark an upload expired while its parts still sit in the bucket,
  and nothing would ever retry. `TestSweeperLeavesUploadActiveIfStorageFails`.
- **`ErrUploadNotActive` is not an error here**: the user may have completed
  or cancelled the upload in the moment between our query and our update.
  Nothing left to do.
- Why can the loop not run forever? Each processed row stops being active
  (expired), so the next query does not return it. If storage fails, we
  return instead of looping.

## `Run`
```go
t := time.NewTicker(interval)
defer t.Stop()
for {
    select {
    case <-ctx.Done(): return
    case <-t.C: ...SweepOnce...
    }
}
```
**Go concept: `time.Ticker` and `select`.** A ticker sends the time on its
channel `t.C` every interval. `select` waits on several channels at once and
runs whichever is ready first. When the server shuts down, `ctx` is cancelled,
`ctx.Done()` becomes ready, and the loop exits: no goroutine is left running.
`defer t.Stop()` releases the ticker.

`main.go` starts it with `go sweeper.Run(ctx, 15*time.Minute)`.

**Several API instances?** Each would run its own sweeper. That is safe:
aborting is idempotent and `EndUpload`'s `AND status='active'` means only one
of them marks each row. Duplicate work, no wrong results.

## What it does not cover, and what does
Storage uploads that never got a database row (the API crashed between
starting the upload in storage and committing the row) are invisible to the
sweeper. Storage's own expiry of incomplete multipart uploads removes them:
MinIO does it after 24 h by default; on R2 it is a lifecycle rule (M11). I
first tried listing orphaned uploads in storage, but MinIO returned nothing
for a prefix listing, so I relied on the provider's expiry instead (ADR 0022).

## Tests (`sweeper_test.go`)
- `TestSweeperExpiresStaleUploads` (real Postgres + MinIO): a fresh upload is
  not swept with a 1 h threshold; with a **negative** threshold ("stale
  before one minute from now") it is: video `abandoned`, storage upload gone,
  and a second sweep finds nothing (idempotent). The negative duration is the
  trick that simulates 24 hours passing without waiting.
- `TestSweeperLeavesUploadActiveIfStorageFails`: the failing aborter makes
  `SweepOnce` return an error, and the video is still `uploading`.
