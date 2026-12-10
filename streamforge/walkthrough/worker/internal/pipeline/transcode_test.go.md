# `worker/internal/pipeline/transcode_test.go`

Real Postgres, real MinIO, generated clips. `uploaded(file, declared)`
reproduces exactly what the API leaves behind after a completed upload
(video queued, original at `originals/<id>/source`, job enqueued) and claims
the job like a worker.

| Test | Proves |
|---|---|
| `TestProbesAndRecordsMetadata` | 2 s clip → duration ≈ 2000 ms, height 240; progress steps `download,probe,probed` in order |
| `TestRotatedVideoRecordsDisplayedHeight` | 320×240 rotated 90° → height 320 |
| `TestNotAVideoFailsPermanently` | text bytes → permanent; through the queue: dead at once, video failed |
| `TestTooLongFailsPermanently` | 3 s clip with a 1 s limit → permanent, message names the limit |
| `TestSizeMismatchIsRetried` | declared size 1 byte off → retryable error |
| `TestMissingOriginalIsRetried` | empty bucket → `storage.ErrNotFound`, retryable |
| `TestRemovedVideoIsSkipped` | removed video → success, nothing probed |
| `TestWorkDirIsCleanedUp` | the work dir is empty afterwards |
