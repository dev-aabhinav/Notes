# `api/internal/upload/sweeper_test.go`

Two tests (explained in more detail at the end of `sweeper.go.md`):

- **`TestSweeperExpiresStaleUploads`** (real Postgres + MinIO): creates an
  upload whose storage side is real. With `StaleAfter: time.Hour` a fresh
  upload is not swept. Then `StaleAfter = -time.Minute`: the cutoff becomes
  "one minute in the future", so the upload counts as stale, which simulates
  24 hours passing without waiting. Checks: 1 expired, video `abandoned`,
  `ListParts` now says `ErrNoSuchUpload` (gone from storage), and a second
  sweep expires 0 (idempotent).
- **`TestSweeperLeavesUploadActiveIfStorageFails`**: `failingAborter`, a
  one-method type that always returns "storage down", satisfies the `Aborter`
  interface. `SweepOnce` must return the error and the video must still be
  `uploading`, so the next sweep retries it. This is why `Sweeper` takes an
  interface instead of `*storage.Client`.

`slog.New(slog.NewTextHandler(io.Discard, nil))`: a logger that writes to
nowhere, so test output stays clean.
