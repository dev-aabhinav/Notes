# M5 summary: playback and CDN

## What was built and why
In cinema terms: the films can now be watched. A viewer asks the box
office (API) about a film; the box office answers with the title and the
address of the **local cinema** (CDN edge) that has the reels. It never
handles reels itself. The local cinema fetches each reel from the vault
once and keeps a copy for every later viewer. In the hall, the
**projectionist** (hls.js) keeps about a minute of reels ready and, between
reels, switches to a sharper or blurrier copy as the delivery van speeds up
or slows down, so the film never stops.

Built:
1. **Watch API** `GET /api/videos/{id}`: ready videos are public; anything
   else is visible to its owner only; strangers get the same 404 as a
   missing id. It returns absolute media URLs built from `MEDIA_BASE_URL`
   (master playlist, poster, thumbnail VTT).
2. **Local edge cache**: an nginx container between browsers and MinIO,
   standing in for Cloudflare. It serves only `/videos/`, obeys the
   worker's Cache-Control, collapses concurrent misses, ignores query
   strings in the cache key, caches 404s for 10 s, adds CORS and
   `X-Cache-Status`. MinIO allows anonymous reads under `videos/` only.
3. **Player** (`VideoPlayer.tsx`): hls.js 1.7.5 with
   `capLevelToPlayerSize`, buffer capped at 60 s, a quality menu
   (`nextLevel`), seek-bar thumbnail previews from the sprite, a stats panel
   (rendition, level downloading, bandwidth estimate, buffer, dropped
   frames, edge HIT/MISS), keyboard shortcuts, error recovery and a native
   HLS fallback.
4. **Watch page** `/watch/<id>` with owner status messages.
5. **Browser test** `web/e2e/watch-abr.mjs`: throttle, recover, no stalls,
   manual quality, preview, stats, second viewer from cache.

Why this way: video bytes must never cross our small API server; a CDN
exists precisely to serve them close to viewers. Testing the CDN behaviour
locally (headers, CORS, path restrictions) catches mistakes before deploy.

```mermaid
flowchart LR
    B[Browser /watch/id] -->|JSON| API[Go API]
    API -->|masterUrl etc.| B
    B -->|m3u8, ts, vtt, jpg| E[edge nginx cache]
    E -->|MISS only| M[(MinIO videos/)]
```

## Problems hit and how they were solved
1. **Throttling did nothing at first.** hls.js's default buffer limit is
   60 MB (about 3 minutes of 720p), so the 60 s test video was fully
   downloaded in seconds, and the throttle had no effect. Fix: cap the
   buffer at 60 s (`maxMaxBufferLength: 60`). That is also right for
   production: most viewers leave early, and every extra minute buffered
   is CDN bandwidth paid for nothing. The test uses a 180 s clip.
2. **`LEVEL_SWITCHED` is not "ABR decided".** It fires when playback
   *reaches* the new level, up to 60 s after the decision. We now track
   two levels: `FRAG_LOADING` (downloading, the decision) and
   `FRAG_CHANGED` (on screen).
3. **Slow recovery after throttling.** Back above 360p in 8 s, but not
   back to 720p within 40 s. Cause: hls.js weights each bandwidth sample by
   its download time; the 15-20 s throttled downloads outweigh ~10 ms local
   ones for a long time, and switching up needs headroom over the next
   level. We **did not tune hls.js to pass**; the test asserts "climbs
   above the throttled level" and reports the time to 720p.
4. **Flaky timing.** A fixed 75 s window for the picture to drop sometimes
   wasn't enough (it depends on how much was buffered). Fix: wait until the
   condition holds, up to 100 s.
5. **A stale Next.js server served the old build.** Killing the `npx`
   process left `next-server` running. Fix: kill both by name and restart.
6. **React lint (`set-state-in-effect`).** Engine detection moved into the
   `useState` initialiser (the player renders only in the browser via
   `ssr: false`); the watch page keys its result by id instead of
   resetting state in the effect.

## Verified results (run in this milestone)
From bench/results/2026-12-10-m5-watch-abr.md (Chrome network emulation,
one viewer, 4 vCPU dev container, generated 180 s 720p clip):
- Throttled to 600 kbps: ABR downloads 480p after **16 s**, 360p after
  **28 s**; the picture follows after 72 s (buffer playing out).
- **0 rebuffering events**; 0 of 4131 frames dropped.
- Throttle removed: back above 360p after 8 s; not back to 720p within 40 s.
- Manual 240p on screen within 4 s.
- Viewer 1: 66 MISS. Viewer 2: **18 of 18 segments HIT**, playlists HIT.
- curl: MISS then HIT; `Cache-Control: public, max-age=31536000, immutable`;
  ACAO `*`; originals 404 through the edge, 403 directly on MinIO.
- A second full run passed with the same pattern (32 s / 76 s / 8 s).
- `go test -race ./...`, golangci-lint, `npm test` (22 tests), lint,
  typecheck and build all pass; CI green on the pushed commits.

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| API returns URLs; browser streams from the CDN | The API can't count bytes watched (views come from player events in M7). |
| URLs built from `MEDIA_BASE_URL` + fixed layout, not stored | The layout is a contract between worker and API; changing it needs a migration of files, not rows. |
| Unfinished videos 404 for non-owners | Owners need a session to see status; no "private link" sharing (not needed). |
| Public, unsigned media URLs | Anyone with the URL can fetch a ready video (fine: ready videos are public). Paid content would need signed URLs. |
| nginx edge locally | One more container; in exchange caching and CORS are tested before deploy. |
| Buffer cap 60 s | Survives a dip of up to ~a minute; a longer outage stalls. Saves bandwidth. |
| hls.js everywhere MSE exists (even Safari) | Ships a large script; in exchange there's a quality menu and stats everywhere. |
| `nextLevel` for manual quality | The picture changes a few seconds later, but with no stall. |
| hls.js pinned exactly | Upgrades are manual, but measured behaviour can't drift. |
| e2e not in CI | Needs the full stack and a processed video; run by hand, results saved. |

Production note (M11): an R2 bucket exposed through a custom domain is
public **as a whole**, so originals need a second private bucket or a
Cloudflare rule allowing only `/videos/*`.

## How to run it
```bash
docker compose -f deploy/docker-compose.yml --env-file .env up -d   # now includes edge + minio-policy
set -a; . ./.env; set +a
go run ./api            # and in another shell: go run ./worker
cd web && npm run dev   # upload in /studio, wait for ready
# open http://localhost:3000/watch/<video id>; press "Stats"
# browser test (production build + full stack):
cd web && npm run build && npx next start &
node e2e/watch-abr.mjs <video id> /tmp/player.png
curl -sI http://localhost:8081/videos/<id>/hls/master.m3u8   # X-Cache-Status
```

## 10 interview questions (with model answers)

**1. Walk me through what happens when someone presses play.**
The watch page calls `GET /api/videos/{id}`, which returns the master
playlist URL on the CDN. hls.js fetches the master playlist (one line per
rendition with its bandwidth and resolution), picks a starting level from a
default estimate capped to the player size, fetches that rendition's
playlist, then segments. It converts each MPEG-TS segment to fragmented MP4
and appends it to a Media Source buffer that the `<video>` plays. After each
download it updates its bandwidth estimate and chooses the level for the
next segment. The CDN serves all of it; the API is only involved once.

**2. Why doesn't the API stream the video?**
Bandwidth and latency. A 720p viewer pulls about 3 Mbps; a hundred viewers
is 300 Mbps through one small server, and they'd all be far from it. A CDN
caches the immutable segments near viewers, so storage and our server see
each file roughly once per edge location. The API stays a small JSON service.

**3. How does adaptive bitrate actually decide?**
hls.js measures each segment's size and download time, feeds that into
moving averages (fast and slow EWMAs, weighted by download duration) and
uses the more conservative one. It picks the highest level whose
advertised BANDWIDTH fits under the estimate times a safety factor, also
considering the buffer: with plenty buffered it can afford risk, with
little it drops faster. That's why we measured BANDWIDTH properly in M4: a
wrong number there makes ABR choose wrongly.

**4. You throttled to 600 kbps but the picture stayed at 720p for over a minute. Is that a bug?**
No, that's the buffer working. ABR switched the downloads to 480p at 16 s
and 360p at 28 s, but up to 60 s of 720p was already downloaded and plays
first. The viewer sees full quality while the player quietly adapts, and
there were zero stalls. The trade-off is that the buffer costs bandwidth if
they leave, which is why we capped it at 60 s instead of the 60 MB default.

**5. Why did quality recover slowly after the throttle was lifted?**
hls.js weights bandwidth samples by how long the download took. Throttled
downloads took 15-20 s; local fast ones about 10 ms, so the old slow samples
dominate for a while, and stepping up requires headroom above the next
level. It's conservative on purpose: oscillating up and down is worse than
recovering a bit slowly. I didn't tune it to pass my test; I documented it.

**6. How did you test the CDN without deploying?**
An nginx reverse-proxy cache in Docker Compose in front of MinIO. It obeys
the same Cache-Control headers Cloudflare would, so I could see a segment
MISS then HIT, confirm the master playlist has a short TTL, check CORS from
the browser, and prove `/originals` isn't reachable. The e2e test measured
that a second viewer got 18/18 segments from cache.

**7. What is request collapsing and why does it matter for video?**
When a new video gets popular, many viewers request the same uncached
segment at the same moment. Without collapsing, each request goes to
storage (a thundering herd). With `proxy_cache_lock`, one request goes to
the origin and the others wait and get the cached copy. Cloudflare has
the same feature (tiered cache and request coalescing).

**8. Why does the media need CORS, and why is `*` safe here?**
hls.js downloads segments with XHR from the web app's origin, and the media
is on another origin, so the browser blocks reading the responses unless
the server sends `Access-Control-Allow-Origin`. `*` is safe because the
media is public and no cookies or credentials are sent to that host. A
wildcard is dangerous only when combined with credentials, which browsers
forbid anyway.

**9. Why 404 instead of 403 for someone else's processing video?**
403 confirms the id exists. With 404 for both "missing" and "hidden",
nobody can discover unreleased videos by probing ids. The owner, identified
by an optional session, gets the real status so they can follow processing.

**10. How would you make this work for private or paid videos?**
Signed URLs or signed cookies on the CDN: the API issues a short-lived
token scoped to `videos/{id}/*`, and the edge validates it before serving.
The cache key must exclude the signature so the content is still cached
once. Plus keys for encryption (HLS AES-128 or DRM) if downloading must be
prevented, not just linking. Our videos are public once ready, so we didn't
add that complexity.

## 5 teach-back questions for you (answer in chat)
1. Explain the difference between the level being downloaded and the
   level on screen, and why our stats panel shows both.
2. If you removed `maxMaxBufferLength: 60`, what would change for a viewer
   on a good connection, for a viewer who leaves after 20 seconds, and for
   our CDN bill?
3. A viewer reports "the video won't play and the console says CORS".
   Name two different causes in our setup and how you'd tell them apart.
4. Why is the edge's cache key `$uri` and not the full URL with the query
   string? What attack or cost does that prevent?
5. Why does the API build media URLs from `MEDIA_BASE_URL` at request time
   instead of storing them in the database, and what would be harder if we
   stored them?
