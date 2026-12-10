# `pkg/store/renditions.go`

## What this file is for (plain English first)
Two things: where a video's outputs live in the vault (key helpers), and the
moment the film is put on the "now showing" board. Publishing must be
**all or nothing**: nobody may ever see a video marked ready without its
list of copies, or a mix of copies from two different attempts.

## Concepts introduced here
- **Transaction**: a group of SQL statements that commit together or not at
  all (`inTx`, from `store.go`).
- **`SELECT ... FOR UPDATE`**: lock the row until the transaction ends.
  Anyone else trying to change or lock it waits.
- **Delete-then-insert**: the simplest way to "replace a set of rows".
- **`COALESCE(a, b)`**: the first non-NULL of its arguments.
- **`pgx.CollectRows`**: scan every row with a function into a slice.

## Block by block

### Key helpers
```go
func VideoPrefix(id string) string { return "videos/" + id + "/" }
func HLSPrefix(id string) string   { return VideoPrefix(id) + "hls/" }
func MasterKey(id string) string   { return HLSPrefix(id) + "master.m3u8" }
```
Keys come only from the video's ID, so a re-run writes the same keys
(idempotency) and the API (M5) can compute the master URL without storing it.
Everything public is under `videos/`; `originals/` stays private.

### `Rendition`
One row: name, width, height, `BitrateKbps` (the **measured average**
including audio and container, not the cap), `PlaylistKey`.

### `FinishTranscode`
```sql
SELECT status FROM videos WHERE id = $1 FOR UPDATE
```
1. Lock the video row. If it doesn't exist (deleted outright) → return
   false, nil. If its status is not `processing` (the owner removed it while
   it was encoding) → return false and change nothing.
2. `DELETE FROM renditions WHERE video_id = $1`, then insert the new rows.
   A re-run that makes fewer rungs (it shouldn't, but a pipeline change
   could) leaves no stale rows.
3. `UPDATE videos SET status = 'ready', failure_reason = NULL,
   published_at = COALESCE(published_at, now())`. A video processed twice
   keeps its first publish date (its place in "newest" lists).

**Why lock first**: a removal (a later milestone adds it) and a publish could race. The
lock makes one wait for the other, so the end state is never "removed but
has fresh renditions" or "ready" after a removal.

**Why this is not fenced by the job's attempt** like the queue's updates:
publishing is idempotent (same video, same outputs). If a worker that lost
its lease publishes anyway, it writes exactly what the new owner would.

### `Renditions`
Lists rows smallest first (`ORDER BY height * width`, i.e. pixel count, so
portrait and landscape sort the same way). Used by tests now, by the watch
API in M5.

## Tests (`worker/internal/pipeline/transcode_test.go`)
`TestFinishTranscode`: publish 240p+360p; reset to processing and publish
only 240p → one row left; removed video → returns false, status and rows
untouched; unknown video id → false, no error. `TestTranscodePublishesVideo`
checks the real rows and `published_at`.

## What would break if removed
- Without the transaction: a crash between "insert renditions" and "mark
  ready" (or the reverse) leaves an inconsistent video.
- Without the status check: a removed video comes back to life as `ready`.
- Without delete-then-insert: stale renditions from an older attempt could
  stay listed and point at files that no longer match.
