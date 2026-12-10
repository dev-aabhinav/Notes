# `worker/internal/pipeline/transcode.go`

## What this file is for (plain English first)
The handler for `transcode` jobs. In M3 it does the first stage only:
fetch the original, check it really is a video within the limits, and
record its duration and height. M4 continues in the same function with
encoding, HLS packaging, thumbnails, and marking the video ready.

Film-studio picture: the editor fetches the reel from the vault, screens it,
writes its running time and screen size on the card. (Making the copies for
every screen size is next week's job: M4.)

## `Downloader` interface
The one storage method needed. Tests can swap in a different bucket to
simulate a missing original.

## `Progress`
The JSON the studio page will show (M6): `{"step":"probe"}`, then
`{"step":"probed","width":1280,"height":720,"durationMs":60000}`.
`omitempty` leaves zero fields out of the JSON.

## `Handle`, step by step
1. `SourceOf(videoID)`: where the original is, its recorded size and the
   video's status. No original at all → permanent (nothing to process).
2. **Status not `processing`** (e.g. removed while the job waited) → return
   nil: the job is no longer relevant, and succeeding is correct.
3. **Private temp dir** per attempt (`os.MkdirTemp(WorkDir, "sf-job-*")`;
   the `*` becomes random characters), removed with `defer os.RemoveAll`
   whatever happens. A crashed attempt's leftovers can never mix with a new
   attempt's files. The local file is always named `source`: never the
   user's filename (no path tricks, no odd characters on the command line).
4. **Download** and compare bytes written with `source_bytes`. A mismatch is
   **retryable**: the user's upload was verified at completion (M2), so a
   difference now means a transfer or storage problem, not a bad file.
   A missing object is also retried (storage hiccup); if it is really gone,
   5 attempts later the job is dead and the video failed.
5. **Probe** and **Validate** (both return permanent errors for bad files).
6. **Record** duration (ms) and displayed height.
7. Report `probed` and return nil.

## Idempotency
Running twice downloads into a new temp dir and writes the same two numbers
again: same result. That's what makes at-least-once delivery safe.

## Note on M3's end state
After this handler succeeds the video stays `processing`, because it has not
been processed yet. That's accurate, if unfinished; M4 makes the job end
with `ready`.

## M4 changes: the whole job

The handler now finishes the work. Film-studio picture, complete: fetch the
reel, screen it, make the copies for every screen, cut them into reels with
reel lists, shoot the poster and contact sheet, put everything in the vault,
then put the film on the "now showing" board.

```mermaid
flowchart TD
    A[SourceOf: status processing?] --> B[download to sf-job-*/source]
    B --> C[probe + validate → SetVideoProbe width, height, duration]
    C --> D["encode(): Plan → encode.Encode (progress %)"]
    D --> E[Poster, Sprite, sprite.vtt]
    E --> F[per rendition: ReadPlaylist, Codecs, Bandwidth → master.m3u8]
    F --> G["upload(): media → playlists → master"]
    G --> H[FinishTranscode: renditions + ready, one transaction]
```

### Renamed interface: `Downloader` → `Storage`
Now two methods: `Download` and `PutFile`. Still an interface so tests can
wrap it (`flakyStorage` fails uploads on purpose).

### New field `EncodeTimeout`
- Applied with `context.WithTimeoutCause(ctx, timeout, errEncodeTimeout)`:
  like `WithTimeout`, but `context.Cause(ctx)` returns our own sentinel
  error, so we can tell "our encode budget ran out" apart from "the worker is
  shutting down" or "lease lost" (those cancel the parent context with
  different causes).
- Only the encoding part (`encode()`) is under the timeout, not download or
  upload.

### `Progress` gained `Percent`
Steps now: `download, probe, probed, encode (with percent), thumbnails,
upload, publish`. The progress callback only reports when the whole percent
changes (FFmpeg reports twice a second; the runner saves at most one value
per heartbeat anyway).

### `encode()`
1. Make `out/hls` and `out/thumbs` in the job's temp dir.
2. `encode.Plan(width, height)` → renditions; `encode.Encode(...)`.
3. Poster, sprite sheet, `sprite.vtt`.
4. For each rendition: read its playlist, read codecs from its first
   segment, measure bandwidth → `Variant`. Write `master.m3u8`.

### `encodeErr`: classifying FFmpeg failures
- Cause is `errEncodeTimeout` → **permanent** ("took longer than 30m0s; the
  video is too long or complex for this worker"). Retrying the same file on
  the same machine would burn another 30 minutes ×4 for the same result.
- Anything else → **retryable**. The probe already proved the file is a
  readable video, so an FFmpeg failure now is more likely a full disk or an
  out-of-memory kill. After 5 attempts the job is dead-lettered anyway.
  Trade-off: a file corrupted halfway through gets 5 encode attempts before
  failing; accepted for simplicity.

### `outputs.rows`
Turns variants into `store.Rendition` rows: `BitrateKbps = Average/1000`
(at least 1, the column's CHECK), `PlaylistKey = videos/{id}/hls/<name>/index.m3u8`.

### Publish
`FinishTranscode` returns `false` if the video left `processing` meanwhile
(removed); the handler still returns nil (the job is done; the uploaded
files go when the video's files are cleaned up).

### Idempotency, updated
A re-run uses a fresh temp dir, re-encodes, overwrites the same keys with
equivalent files and replaces the rows. A run that sees `ready` returns at
step 2 without doing anything.

### Measured
Whole job for a 60 s 1080p30 generated clip: 46.5 s; 60 s 720p: 21.8 s
(4 vCPU dev container, local MinIO; bench/results/2026-12-10-m4-transcode.md).

## M6 changes
- Uses the new `tracker` (see `progress.go.md`): `step("download")`,
  `step("probe")`, `probed(width, height, duration, rendition names)`,
  `step("encode")` with `percent(...)` from FFmpeg's progress, then
  `thumbnails`, `upload`, `publish`, and `done()` after `FinishTranscode`.
- The old local `Progress` struct (with a separate `"probed"` step) was
  removed; probe results are now fields on the same Progress.
- `encode()` now takes the planned renditions and the tracker, so it can
  report percentages through it.

## M8 changes
- `Handle` is now a thin wrapper around `run(ctx, j, tr)`, which returns
  the length of the video it transcoded:
  - on error: `tr.fail(err)` (the step's span shows the error);
  - on success: `Metrics.transcoded(length, time since start)` feeds the
    "processing time per minute of video" counters (0 length = nothing was
    transcoded, e.g. the video was removed, so nothing is added).
- Each step uses the context `tr.step` returns (`sctx`), so a step's SQL
  and storage calls nest under it in the trace.
- After probing, the probe span gets `video.width`, `video.height`,
  `video.duration_s` and `renditions` attributes: the trace says what was
  being encoded.
- Inside `encode()`, steps derive from the timeout context, so the 30
  minute limit still applies.
- `Metrics *Metrics` field (nil = none).
