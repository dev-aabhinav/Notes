# M4 summary: transcoding to HLS

## What was built and why
In film-studio terms: the editors now make the copies. For each delivered
film they decide which screen sizes to copy it for (never bigger than the
original), screen it **once** while a splitter feeds every copy machine, cut
every copy into 4-second reels at exactly the same moments, write a reel
list per copy and a master list saying how much bandwidth each copy needs
(measured, not guessed), shoot a poster and a contact sheet for the lobby,
put everything in the vault with "keep for a year" labels (the master list
"5 minutes"), and only then put the film on the "now showing" board, in one
move.

```mermaid
flowchart LR
    O[(original)] --> P[probe]
    P --> L[ladder: 240p..1080p<br/>≤ source, shorter side]
    L --> E[one ffmpeg: decode once,<br/>split, x264 CRF 23 + cap,<br/>keyframes every 2 s]
    E --> H[HLS: 4 s aligned segments<br/>+ index.m3u8 per rung]
    P --> T[poster, sprite, VTT]
    H --> M[master.m3u8<br/>measured BANDWIDTH, CODECS]
    M --> U[upload: media → playlists → master]
    T --> U
    U --> R[(one tx: renditions + ready)]
```

Built:
- **`worker/internal/encode`** (new): `Plan` (the ladder), `Args`/`Encode`
  (one FFmpeg run, progress from `-progress`), `ReadPlaylist`/`Bandwidth`/
  `Codecs`/`MasterPlaylist`, `Poster`/`PlanSprite`/`Sprite`/`SpriteVTT`.
- **`worker/internal/pipeline`**: the transcode job now runs to the end;
  `upload.go` uploads in three phases, 8 at a time, with Content-Type and
  Cache-Control; `EncodeTimeout` (permanent on expiry).
- **`pkg/store`**: migration 00003 (allow 360p), `FinishTranscode` (the
  publish transaction), `Renditions`, key helpers, `SetVideoProbe` stores
  width, **`CheckSchema`** (API and worker refuse to start on an old schema).
- **`pkg/storage`**: `PutFile` (with headers) and `Head`.
- **Docs**: docs/VIDEO_PIPELINE.md (exact commands, every flag explained),
  ADR 0024, ADR 0009/0010 updated, ARCHITECTURE §4/§7/§8 and header,
  RUNBOOK (encode failures, schema check), README status M4 and the first
  measured results, bench/results/2026-12-10-m4-transcode.md.

## Problems hit and how they were solved
- **Schema drift in a real run.** The benchmark worker (with migration 00003
  compiled in) ran against a database without it. All three jobs encoded for
  15-45 s and then failed: `violates check constraint
  "renditions_name_check"`. The retry design worked (after `api migrate`,
  attempt 2 succeeded), but the failure came late and looked confusing. Fix:
  `store.CheckSchema` at API and worker startup, a runbook entry, and the
  rule "migrate first, then deploy".
- **Test helper bugs in my own test code**: ffprobe's `compact` output lists
  MPEG-TS streams twice (under programs and streams); switched to JSON.
  Then `W, H int \`json:"width"\`` gave both fields one tag, so Go's JSON
  decoder silently filled neither (sizes read as 0x0). Each field needs its
  own tag.
- **"Never upscale" was not literally true at first**: `even()` rounded to
  nearest, so an odd source dimension could gain a pixel. Changed to round
  down (with a tiny epsilon so float maths like 719.9999 still counts as 720).
- **Local signup rate limit** blocked the benchmark's test accounts
  (`429`): flushed local Redis. Working as designed.
- **Docker was down again** in the new container: restarted dockerd and Compose.

## Verified results (run in this milestone)
- `go test -race -count=1 ./...`: every package passes (encode 10 s and
  pipeline 9-10 s locally, so the FFmpeg tests really ran).
  golangci-lint: 0 issues; gofmt clean.
- CI run 48554469423 green (go and web jobs). CI installed FFmpeg 8.0.1
  (local is 6.1.1); encode tests took 14.9 s and pipeline 12.2 s there, so
  they ran rather than skipped.
- `TestEncodeLadderAligned`: 4 renditions of a 9 s clip have identical
  segment lists (4.000, 4.000, 1.000 s).
- Real binaries, three generated clips uploaded through the real API
  (bench/results/2026-12-10-m4-transcode.md; 4 vCPU Xeon @ 2.3 GHz dev
  container, local MinIO):
  - 60 s 720p → 4 renditions, whole job **21.8 s**;
  - 60 s 1080p → 5 renditions, **46.5 s**;
  - 20 s portrait 1080x1920 → 5 renditions (240x426 ... 1080x1920), **15.7 s**.
- Every rendition of all three decoded with no errors, read over HTTP through
  the master playlist. Posters and sprites had the planned sizes.
- Not measured yet: per-step timings, real footage, 10-minute videos, R2
  upload times, multiple workers.

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Ladder 240/360/480/720/1080 by shorter side, never upscale (360p added) | One more rendition to encode and store; much better ABR steps. |
| One FFmpeg run with `split` | Decodes once and keeps timing identical; one big process (can't spread rungs across machines). |
| CRF 23 + `-maxrate`/`-bufsize` | Efficient on easy content, capped on hard content; output size is less predictable than CBR. |
| Keyframes every 2 s, no scene-cut keyframes, 4 s segments | Guaranteed alignment; slightly worse quality at hard cuts. |
| Measured BANDWIDTH (peak of segments ≥ 2 s) and read-back CODECS | Needs a measuring step and an extra ffprobe per rung; honest numbers. |
| Segments, rendition playlists, thumbs `immutable` for a year; master 5 min | Files can never change once ready; a future re-encode needs a new prefix. |
| Keep originals | Storage cost; keeps re-encoding possible. Revisit in M11. |
| FFmpeg errors retryable, timeout permanent | A file broken mid-way gets 5 attempts; a too-slow video fails fast. |
| `CheckSchema` at startup | A new binary can't start until migrations run; enforces deploy order. |

## How to run it
```bash
docker compose -f deploy/docker-compose.yml --env-file .env up -d
set -a; . ./.env; set +a
go run ./api migrate          # required now: API and worker refuse an old schema
go run ./api &
go run ./worker &
# upload through http://localhost:3000/studio, then:
psql "$DATABASE_URL" -c "SELECT status, duration_ms, source_width, source_height FROM videos ORDER BY created_at DESC LIMIT 1"
psql "$DATABASE_URL" -c "SELECT name, width, height, bitrate_kbps FROM renditions ORDER BY height"
# files: MinIO console http://localhost:9001 → bucket → videos/<id>/
```
Tests: `go test -race ./...` with the `TEST_*` variables (needs ffmpeg).

## 10 interview questions (with model answers)

1. **Walk me through what happens to a video after upload.**
   A worker claims the job, downloads the original to a private temp dir,
   ffprobes it (rejecting non-videos and over-limit files permanently),
   plans renditions up to the source's size, runs one FFmpeg process that
   decodes once and encodes every rendition into 4-second HLS segments,
   makes a poster and a sprite sheet, measures the segments to write the
   master playlist, uploads everything with cache headers (master last), and
   then in one transaction inserts the rendition rows and marks the video
   ready.

2. **How do you choose renditions? What about portrait videos?**
   A fixed ladder of 240p, 360p, 480p, 720p, 1080p, keeping only rungs no
   bigger than the source, measured on the shorter side. So a 720p upload
   gets four rungs, and a 1080x1920 phone video gets a 1080x1920 top rung,
   the same pixel budget as landscape 1080p. Sizes keep the aspect ratio and
   are rounded down to even numbers because 4:2:0 H.264 needs even sizes.

3. **Why must keyframes be aligned across renditions, and how do you do it?**
   The player switches quality at segment boundaries, and a segment must
   start with a keyframe. If segment 7 of 480p and segment 7 of 720p covered
   different times, switching would jump or stall. I force keyframes at
   every multiple of 2 seconds with `-force_key_frames`, turn off scene-cut
   keyframes with `-sc_threshold 0`, and cut 4-second segments, so every
   rendition is cut at the same instants. A test checks the `#EXTINF` lists
   are identical across renditions.

4. **Why one FFmpeg process instead of one per rendition?**
   Decoding is a big part of the work; with `split` the source is decoded
   once and the frames go to every scaler and encoder. It also guarantees
   all renditions see the same timestamps. The cost is one large process
   per video, so rungs can't be spread across machines; at this scale that
   is fine.

5. **What do BANDWIDTH and AVERAGE-BANDWIDTH mean, and how do you compute them?**
   BANDWIDTH is the peak bitrate, which the player compares with its
   measured throughput to choose a rendition; AVERAGE-BANDWIDTH is the
   average. I compute both from the real segment files: bytes × 8 divided by
   each segment's duration, so they include audio and container overhead. I
   skip segments shorter than 2 seconds for the peak because the leftover
   last segment's fixed overhead gives a meaningless rate. Configured
   bitrates would overstate it for constant-quality output.

6. **Explain CRF with maxrate and bufsize.**
   CRF is constant quality: the encoder spends what each scene needs, so a
   static slide is tiny and confetti is big. Alone it can spike far above
   what a connection can carry, so I add `-maxrate` and `-bufsize`, which
   limit the bitrate averaged over a buffer window. The result is good
   quality per byte on easy content and a guaranteed ceiling per rendition.

7. **What are your caching rules for the output, and what do they imply?**
   Segments, rendition playlists and thumbnails get `max-age` of a year and
   `immutable`, because they never change once the video is ready; the CDN
   can serve them without touching storage. The master gets 5 minutes,
   because it's the one file a future re-encode would change. The implication
   is a promise: content under a ready video's prefix must never change, so
   a re-encode would write to a new prefix and switch the master.

8. **How is the job idempotent if it can run twice?**
   Everything is keyed by the video ID: a fresh temp dir per attempt, fixed
   object keys, so a re-run overwrites with equivalent files, and the publish
   transaction deletes and re-inserts the rendition rows. If the video is
   already ready, the handler returns immediately. The master is uploaded
   last, so a failed upload never leaves a master pointing at missing files.

9. **How do you handle FFmpeg failures and slow encodes?**
   FFmpeg runs through `exec.CommandContext`, so shutdown, lease loss or the
   encode timeout kill it. A non-zero exit is retryable, because the probe
   already proved the file is readable, so it's more likely a full disk or
   an OOM kill; after five attempts it's dead-lettered. Exceeding
   `ENCODE_TIMEOUT` is permanent, because the same file on the same machine
   would time out again. I tell timeout apart from shutdown with
   `context.WithTimeoutCause`.

10. **Tell me about a bug you found while measuring.**
    The benchmark worker had a new migration compiled in that the database
    hadn't applied, so every job encoded for up to 45 seconds and then failed
    inserting a 360p row. The retries recovered after I migrated, but the
    failure was late and confusing. I added a startup check comparing
    embedded migrations with the database, so new code refuses to start
    against an old schema. It enforces the deploy order "migrate first", and
    old code can still run against a newer schema, which keeps rolling
    deploys possible.

## 5 teach-back questions for you (answer in chat)
1. A 1000x700 video is uploaded. Which renditions are made, at what exact
   sizes, and why is there no 720p?
2. What would go wrong for a viewer if we removed `-sc_threshold 0`? Explain
   in terms of keyframes, segments and switching.
3. The 1080p portrait rendition measured 5285 kbps on average, but the 1080p
   cap is 5000 kbps. Is that a bug? Explain where the extra comes from.
4. Why is the master playlist cached for only 5 minutes while segments are
   cached for a year? What promise does the one-year cache force us to keep?
5. A worker uploads all segments and then crashes before uploading the
   master. Walk through what happens next, step by step, until the video is
   ready.
