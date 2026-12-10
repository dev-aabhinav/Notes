# `worker/internal/pipeline/upload.go`

## What this file is for (plain English first)
The copies are made; now they go into the vault (object storage), labelled so
the local cinemas (the CDN) know what each file is and **how long they may
keep a copy**. Order matters: reels first, then each reel list, and the master
list last, so anyone who can read a list can always find every reel on it.

```mermaid
sequenceDiagram
    participant W as Worker
    participant S as Object storage
    W->>S: phase 1: all seg_*.ts, poster.jpg, sprite.jpg, sprite.vtt (8 at a time)
    W->>S: phase 2: 240p/index.m3u8 ... 1080p/index.m3u8
    W->>S: phase 3: master.m3u8
    Note over W,S: any failure stops the phase → job retried, no master left behind
```

## Concepts introduced here
- **Content-Type**: tells the browser what a file is. Players check it;
  `application/vnd.apple.mpegurl` for playlists, `video/mp2t` for TS
  segments, `image/jpeg`, `text/vtt`.
- **Cache-Control**: how long browsers and CDNs may reuse a copy without
  asking again. `max-age=31536000` = one year in seconds; `immutable` = "this
  will never change, don't even revalidate".
- **errgroup** (`golang.org/x/sync/errgroup`): run goroutines, wait for all,
  return the first error; `WithContext` cancels the others on that first
  error; `SetLimit(8)` caps how many run at once.
- **`filepath.WalkDir`**: visit every file under a directory.
- **Go 1.22 loop variables**: each loop iteration gets a fresh `path`, so
  capturing it in `g.Go(func() ...)` is safe (before 1.22 this was a classic bug).

## Block by block

### Cache constants
- Segments, rendition playlists, thumbnails: **one year, immutable**. A VOD
  rendition playlist is complete and never changes; segments never change.
  The CDN can serve them forever without asking storage.
- Master: **5 minutes**. It is the one file a future re-encode (adding a
  rung, AV1) would change, and it is tiny. 5 minutes is how long a change
  could take to reach everyone.
- **The promise this creates** (ADR 0024): files under `videos/{id}/` must
  never change once a video is ready; a future re-encode must use a new
  prefix. Re-runs today only happen *before* ready (retries, replays), when
  nothing is public or cached.

### `uploadConcurrency = 8`
Segments are a few hundred KB; time goes on request round trips, not bytes.
8 in flight hides latency without flooding storage. A 60 s video with 5
renditions is ~75 segments plus 9 other files.

### `upload`
1. Walk `out.dir`, sort files into `media` (everything not `.m3u8`) and
   `playlists`, skipping `master.m3u8`.
2. Three phases, each its own errgroup: media, playlists, then
   `[]string{master}`. `g.Wait()` returns the first error; we return it as
   a **retryable** error (the job runs again and re-uploads everything; same
   keys, same bytes).
3. The key: `store.VideoPrefix(id)` + the path relative to `out.dir`, with
   `filepath.ToSlash` (object keys always use `/`, even on Windows).

### `headers`
Picks Content-Type and Cache-Control from the file name. Unknown extensions
get `application/octet-stream` (none exist today).

## Tests (in `transcode_test.go`)
- `TestTranscodePublishesVideo` checks size, Content-Type and Cache-Control of
  the master, a rendition playlist, a segment, the poster, sprite and VTT.
- `TestUploadFailureIsRetried`: a storage wrapper that fails after 2 uploads →
  retryable error, video still `processing`, **no master in storage**; then
  a retry with real storage succeeds and the video is `ready`.

## What would break if removed
- Wrong Content-Type: Safari's native HLS refuses playlists not served as an
  HLS type; some CDNs won't compress or cache correctly.
- No Cache-Control: every viewer's every segment goes back to storage (cost,
  latency); the CDN's whole point disappears.
- Master uploaded early: a crash mid-upload could leave a master pointing at
  segments that don't exist.
