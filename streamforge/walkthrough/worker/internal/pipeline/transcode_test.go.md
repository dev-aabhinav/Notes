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

## M4 changes
New and rewritten tests (real Postgres + MinIO + FFmpeg):
- `TestTranscodePublishesVideo` (replaces `TestProbesAndRecordsMetadata`):
  a 5 s 640x360 clip with sound → step order
  `download,probe,probed,encode,thumbnails,upload,publish`, encode percents
  reaching ≥90, duration/width/height recorded, status `ready` with
  `published_at`, rendition rows 240p (426x240) and 360p only (never above
  the source), every object's Content-Type and Cache-Control, master
  contents (codecs, no 480p), 5 cues in `sprite.vtt`.
- `TestRotatedSilentVideo`: stored 320x240 flagged "rotate 90" → recorded
  as 240x320, one rendition 240x320, master without `mp4a`.
- `TestFinishTranscode`: the publish transaction (see `renditions.go.md`).
- `TestEncodeTimeoutIsPermanent`: a 50 ms budget → permanent error naming it.
- `TestUploadFailureIsRetried`: `flakyStorage` (embeds the real storage and
  overrides `PutFile`; a `sync.Mutex` guards its counter because uploads run
  in parallel) → retryable, still `processing`, no master; then a real
  retry → `ready`.
- Helpers: `meta` now also returns width; `download` fetches an object as a
  string.

**Go concept: struct embedding to override one method.** `flakyStorage`
embeds `pipeline.Storage`, so it automatically has `Download`; defining
`PutFile` on it replaces just that one. A tiny test double without a mocking
library.

## M6 changes
The end-to-end transcode test now checks the final saved progress: step
`done`, steps in order `download, probe, encode, thumbnails, upload,
publish`, each with an end time, and renditions `240p, 360p` for the small
test clip.
