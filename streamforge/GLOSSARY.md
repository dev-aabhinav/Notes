# StreamForge glossary

Plain-English first, then the technical meaning. Grows every milestone.
Film-studio analogy in *italics* where it helps.

## Video
- **Codec**: the method used to compress video or audio (H.264, AV1, AAC). Raw
  video is enormous; a codec throws away detail the eye will not miss.
- **Container**: the file format that holds compressed video + audio + timing
  together (MP4, MPEG-TS, MKV). Codec = how it is squeezed; container = the box.
- **H.264 (AVC)**: the most widely supported video codec; plays on nearly
  every device, often in hardware.
- **AAC**: the standard audio codec paired with H.264.
- **AV1 / VP9**: newer codecs that make smaller files at the same quality but
  are much slower to encode.
- **Resolution**: picture size in pixels, named by height: 240p, 480p, 720p,
  1080p.
- **Bitrate**: how many bits per second the video uses (e.g. 3000 kbps).
  Higher = better quality and bigger files.
- **Rendition**: one encoded copy of a video at a particular resolution and
  bitrate. *A print of the film for one screen size.*
- **Rendition ladder**: the set of renditions we produce (240p/480p/720p/1080p).
- **Transcoding**: decoding a video and re-encoding it in another codec,
  resolution or bitrate. *Making copies of the film for small and big screens.*
- **FFmpeg / ffprobe**: the standard open-source tools to transcode video and to
  inspect a file (duration, resolution, codecs).
- **x264 preset (`veryfast`)**: trade-off knob between encode speed and file
  size; faster presets give slightly bigger files.
- **Keyframe (I-frame)**: a full picture; other frames only store changes. A
  player can only start or switch quality at a keyframe.
- **HLS (HTTP Live Streaming)**: Apple's streaming format: video cut into
  short segments plus playlists, all plain files over HTTP.
- **Segment**: a few seconds of video in its own small file. *A short reel.*
- **Playlist (`.m3u8`)**: a text file listing segments in order (media playlist)
  or listing renditions (master playlist). *The list of reels.*
- **ABR (adaptive bitrate)**: the player measures download speed and picks the
  rendition that fits, switching as conditions change. *The projectionist
  switching to a smaller reel when the power is weak.*
- **MPEG-DASH**: an alternative to HLS with the same idea; not native on Safari.
- **Progressive download**: playing one MP4 while it downloads; no ABR.
- **Sprite sheet**: one image containing a grid of small frames, used for
  preview thumbnails when hovering over the timeline.
- **Poster**: the still image shown before playback.

## Storage and delivery
- **Object storage**: stores files ("objects") by key in buckets, accessed over
  HTTP (S3 API). *The vault.*
- **Bucket / key / prefix**: a bucket is a top-level container; a key is an
  object's full name (`videos/42/hls/720p/seg_00001.ts`); a prefix is the start
  of a key used like a folder.
- **S3 API**: Amazon S3's HTTP interface, which R2 and MinIO also speak.
- **Cloudflare R2**: Cloudflare's S3-compatible object storage with no egress fees.
- **MinIO**: S3-compatible object storage you run yourself; our local stand-in for R2.
- **Egress**: data sent out of a cloud provider to the internet; usually billed per GB.
- **Presigned URL**: a URL with a time-limited signature that lets whoever
  holds it do one specific action (e.g. PUT this part) without credentials.
  *A one-time permission slip to enter the vault.*
- **Multipart upload**: uploading one object as many independently sent parts,
  then asking storage to stitch them. Enables parallel and resumable uploads.
- **ETag**: an identifier storage returns for each uploaded part; needed to
  complete a multipart upload.
- **CORS**: browser rule that blocks a page from calling another origin unless
  that origin allows it via response headers.
- **CDN (content delivery network)**: servers around the world caching copies
  of files near users. *Local cinemas in every city.*
- **Cache hit / miss**: the CDN had the file (hit) or had to fetch it from the
  origin (miss). **Origin**: where the original files live (our bucket).
- **`Cache-Control: immutable`**: tells caches the file will never change.

## Backend
- **API**: the program that answers HTTP requests from the web app.
- **Endpoint / route**: one URL + method the API handles (`GET /healthz`).
- **Middleware**: code that wraps every request (logging, auth, recovery).
- **Health check (liveness)**: a cheap endpoint saying "this process is up".
  **Readiness**: "this process can serve traffic right now" (e.g. DB reachable).
- **Graceful shutdown**: on a stop signal, stop taking new work but finish
  what is in progress.
- **Signal (SIGTERM, SIGINT, SIGKILL)**: OS messages telling a process to stop.
  SIGTERM/SIGINT can be handled; SIGKILL cannot.
- **Slowloris**: an attack that holds connections open by sending headers
  very slowly; prevented by header timeouts.
- **Structured logging**: logs as key/value data (JSON), not free text.
- **Job queue**: a list of work items waiting to be processed by workers.
  *The editing room's to-do board.*
- **Worker**: a process that takes jobs off the queue and does them. *An editor.*
- **Visibility timeout / lease**: a claimed job is hidden from other workers
  until a deadline; if the worker does not finish or extend it, the job
  becomes available again.
- **Heartbeat**: a periodic "I'm still alive" update that extends a lease.
- **Retry with exponential backoff**: retry a failed job after growing delays
  (e.g. 10 s, 20 s, 40 s) so a struggling dependency is not hammered.
- **Dead-letter queue (DLQ)**: where jobs go after too many failures, for a
  human to inspect.
- **Idempotent**: doing it twice has the same effect as doing it once.
- **Idempotency key**: a unique key that stops the same request/job being
  created twice.
- **`SELECT ... FOR UPDATE SKIP LOCKED`**: Postgres: lock the rows I select, and
  skip rows another transaction already locked instead of waiting.
- **Transaction**: a group of database changes that all happen or none do.
- **Migration**: a versioned script that changes the database schema.

## Security and accounts
- **argon2id**: a password hashing algorithm designed to be slow and use lots
  of memory, so stolen hashes are expensive to crack.
- **Session**: server-side record that a user is logged in, referenced by a
  random token in a cookie.
- **HttpOnly cookie**: a cookie JavaScript cannot read (protects against XSS).
- **SameSite=Lax**: the cookie is not sent on most cross-site requests
  (protects against CSRF).
- **XSS / CSRF**: injecting script into a page / tricking a browser into
  sending an authenticated request from another site.
- **JWT**: a signed token that carries claims; hard to revoke early.
- **Invite code**: a code that unlocks uploading for an account.
- **Rate limiting**: capping how many requests a client may make per time window.

## Databases (added in M1)
- **Connection pool**: a set of open database connections lent out to queries,
  so each query does not pay for a new connection.
- **Foreign key / `ON DELETE CASCADE`**: a column that must match a row in
  another table / delete dependent rows automatically.
- **CHECK constraint**: a rule every row must satisfy, enforced by the database.
- **Partial index**: an index containing only rows that match a condition.
- **Composite primary key**: a primary key made of several columns.
- **Denormalisation**: storing a derived copy (e.g. total views) to make reads cheap.
- **Row lock**: a lock an UPDATE takes on the rows it changes until commit;
  other writers to those rows wait.
- **Advisory lock**: an application-defined lock Postgres holds on a number,
  used to make migrations run one at a time.
- **SQLSTATE 23505**: Postgres's error code for a unique-constraint violation.
- **Placeholder (`$1`)**: a parameter sent separately from SQL text; prevents
  SQL injection.
- **SQL injection**: user input changing the structure of a query.
- **`RETURNING`**: makes INSERT/UPDATE return the affected rows.
- **JOIN**: combine rows of two tables that match a condition.
- **Upsert (`ON CONFLICT DO UPDATE`)**: insert, or update if the row exists.
- **goose**: the migration tool; `goose_db_version` records applied migrations.
- **pgx**: the Go Postgres driver we use.
- **Integration test**: a test that uses real dependencies (Postgres, Redis).

## Security (added in M1)
- **PHC string format**: `$argon2id$v=19$m=...,t=...,p=...$salt$hash`; stores
  algorithm and parameters with the hash.
- **Timing attack**: learning secrets from how long responses take.
- **Constant-time comparison**: compares all bytes regardless of where they differ.
- **User enumeration**: discovering which emails have accounts from responses.
- **Fail open / fail closed**: when a safety component breaks, allow / deny.
- **Fixed-window rate limit**: count attempts per key per time window.
- **X-Forwarded-For**: header proxies append client addresses to; only the
  entries added by your own proxies are trustworthy.
- **CORS preflight**: the browser asking a server for permission before a
  cross-origin request with non-simple content (like JSON).
- **Insecure direct object reference (IDOR)**: letting a user act on another
  user's object by changing an ID in the request.
- **401 vs 403**: not authenticated vs authenticated but not allowed.
- **Liveness vs readiness probe**: restart-if-failing vs stop-routing-if-failing.

## Go
- **Module / package**: a module is a versioned collection of packages
  (`go.mod`); a package is one folder of `.go` files.
- **`package main`**: builds an executable; starts at `func main()`.
- **Exported / unexported**: capitalised names are visible to other packages.
- **Goroutine**: a lightweight concurrent function (`go f()`).
- **Channel**: a typed pipe between goroutines; `<-ch` receives/waits.
- **`context.Context`**: carries cancellation and deadlines through calls.
- **`defer`**: run this call when the function returns.
- **Interface**: a set of methods; any type with those methods satisfies it implicitly.
- **Struct tag**: metadata on a struct field, e.g. `json:"status"`.
- **Panic / recover**: Go's crash mechanism for programmer errors / catching it.
- **`-ldflags -X`**: set a string variable at link time (version info).
- **Race detector (`-race`)**: finds unsynchronised concurrent memory access.
- **chi**: a small HTTP router for Go's `net/http`.
- **`//go:embed`**: compiler directive that puts files inside the binary.
- **`internal/` package**: importable only from within its parent tree.
- **Sentinel error / `errors.Is` / `errors.As`**: a fixed error value / compare
  by value through wrapping / find an error of a given type.
- **Error wrapping (`%w`)**: adding context while keeping the original error.
- **Method / receiver**: a function attached to a type, `func (s *Store) X()`.
- **Closure**: a function value that captures variables from where it was made.
- **`select`**: wait on several channel operations, run the first ready one.
- **Buffered channel**: a channel that holds N values without a receiver.
- **`sync.WaitGroup` / `sync.Mutex`**: wait for N goroutines / mutual exclusion.
- **Type assertion (`x.(T)`)**: get the concrete type out of an interface value.
- **Rune**: one Unicode character (a string is UTF-8 bytes).
- **`t.Helper`, `t.Cleanup`, `t.Skip`, `t.Run`**: testing helpers: report at caller /
  run after the test / skip / subtest.
- **Toolchain directive**: Go downloads the Go version a module needs.

## Frontend
- **Rewrite (Next.js)**: server-side proxy rule mapping a path to another URL.
- **Next.js App Router**: routes defined by folders in `app/`.
- **Server Component / Client Component**: rendered on the server with no JS
  shipped / rendered in the browser for interactivity (`"use client"`).
- **Tailwind CSS**: utility classes (`text-4xl`) instead of custom CSS files.
- **hls.js**: JavaScript library that plays HLS in browsers without native support.
- **MSE (Media Source Extensions)**: browser API that lets JavaScript feed
  video data to a `<video>` element.

## Tooling and ops
- **Docker image / container / volume**: packaged filesystem / running instance
  / persistent disk managed by Docker.
- **Docker Compose**: runs several containers from one YAML file.
- **CI/CD**: automatically build and test every push / deploy when tests pass.
- **GitHub Actions**: GitHub's CI/CD; workflows → jobs → steps.
- **ADR (Architecture Decision Record)**: a short document recording one
  decision, its alternatives and trade-offs.
- **Prometheus / Grafana / OpenTelemetry**: metrics collection / dashboards /
  tracing standard.
- **Trace / span**: the timeline of one request across services / one timed step in it.
- **k6**: load-testing tool with JavaScript scenarios.
- **Free tier**: a provider's monthly allowance before charges begin.
- **Scale to zero**: a service stops running when idle and starts on demand.

## Uploads and storage (M2)
- **Object storage / bucket / key**: files ("objects") stored by name ("key")
  in a top-level container ("bucket"), reached over HTTP. S3, R2, MinIO.
- **Multipart upload**: uploading one object as numbered parts (1-10,000,
  each ≥ 5 MiB except the last) that storage stitches together on "complete".
- **Upload id**: storage's identifier for one multipart upload in progress.
- **Presigned URL**: a URL carrying a signature that grants one specific
  action (e.g. PUT part 3, exactly N bytes) until it expires.
- **HMAC signature**: a keyed hash proving a message was made by someone
  holding the secret key and was not changed.
- **ETag**: storage's fingerprint of an object or part's content.
- **ListParts / CompleteMultipartUpload / AbortMultipartUpload**: ask which
  parts arrived / stitch them / discard them.
- **Path-style vs virtual-host style URL**: `host/bucket/key` vs `bucket.host/key`.
- **Lifecycle rule**: a bucket setting that deletes or aborts things after a
  time (e.g. incomplete multipart uploads after 1 day).
- **CORS**: browser rules for which other origins a page may send requests
  to; storage must allow `PUT` from our site for direct uploads.
- **MIME type**: a label like `video/mp4` naming a kind of data.
- **MiB vs MB**: 1,048,576 bytes vs 1,000,000 bytes.
- **Resumable upload**: an upload that continues from where it stopped
  instead of starting over.
- **Exponential backoff with jitter**: waiting longer after each failure
  (1 s, 2 s, 4 s...) with a random amount, so many clients don't retry in sync.
- **Thundering herd**: many clients hitting a server at the same moment,
  e.g. all retrying together.
- **Idempotent**: doing it twice has the same effect as doing it once.
- **Idempotency key**: a unique value identifying one piece of work, so a
  duplicate request is recognised and skipped.
- **Row lock (`SELECT ... FOR UPDATE`)**: locks the selected rows until the
  transaction ends; others wanting the same lock wait.
- **Partial index**: an index over only the rows matching a `WHERE`.
- **SQLSTATE**: the five-character standard error code on every Postgres error.
- **Sweeper**: a background job that periodically cleans up abandoned things.
- **Orphan**: a resource whose owner record is gone (e.g. a storage upload
  with no database row).
- **Ticker (Go)**: sends the time on a channel at a fixed interval.
- **`select` (Go)**: waits on several channel operations, runs the first ready.
- **Closure**: a function that uses variables from the code around it.
- **Struct embedding (Go)**: including a type in a struct without a field name,
  promoting its fields.
- **Struct tag (Go)**: metadata after a field, e.g. `json:"name"` or `json:"-"`.
- **Variadic parameter (Go)**: `nums ...int`: any number of arguments as a slice.
- **XMLHttpRequest (XHR)**: older browser HTTP API; unlike `fetch`, it reports
  upload progress.
- **Blob / `File.slice`**: a reference to bytes; slicing is lazy (no read
  until sent).
- **`localStorage`**: per-site key/value strings in the browser that survive reloads.
- **Object URL (`blob:`)**: a temporary URL for a local file or blob.
- **Generation counter (`runId`)**: a number bumped on cancel so stale async
  work can tell it is no longer current.
- **`useRef` / `useEffect` / `useCallback` (React)**: a value kept across
  renders without re-rendering / run code after render, with cleanup / a
  function with a stable identity.
- **Controlled input (React)**: an input whose value comes from React state.
- **Vitest**: a JavaScript test runner (`describe`, `it`, `expect`).
- **Playwright**: a library that drives real browsers for end-to-end tests.
- **End-to-end (e2e) test**: tests the whole system as a user would.
- **CDP (Chrome DevTools Protocol)**: low-level control of Chromium, e.g.
  network throttling.

## Queue and workers (M3)
- **Job queue**: a list of work items that workers take one at a time.
- **At-least-once delivery**: every job runs at least once, maybe more (after
  a crash); handlers must therefore be idempotent.
- **`FOR UPDATE SKIP LOCKED`**: lock the selected rows, skipping rows others
  have locked instead of waiting: many workers, no duplicates, no waiting.
- **Lease / visibility timeout**: a claim that expires unless renewed.
- **Heartbeat**: a periodic "still working" message that renews a lease.
- **Reaper**: background step returning jobs with expired leases to the queue.
- **Fencing token**: a number that increases with each new owner; writes with
  an old number are rejected (here: the job's attempt count).
- **Zombie worker**: a worker that froze past its lease and later resumes,
  unaware it no longer owns its job.
- **Poison pill / poison job**: a job that fails (or crashes its worker)
  every time.
- **Dead-letter queue (DLQ)**: where jobs go after too many failures, for a
  human to inspect and replay.
- **Replay**: putting a dead job back into the queue.
- **Permanent vs retryable error**: retrying cannot help vs might help.
- **Equal jitter**: half the backoff fixed, half random.
- **Graceful shutdown**: on SIGTERM, stop taking work, finish or hand back
  current work, then exit.
- **SIGTERM / SIGKILL**: polite "please stop" (catchable) / immediate kill
  (cannot be caught; no cleanup runs).
- **Data-modifying CTE**: `WITH x AS (UPDATE ... RETURNING ...)`: several
  changes in one atomic SQL statement.
- **Helper process (testing)**: a test re-running its own binary as a child
  process, e.g. to kill it.
- **ffprobe**: FFmpeg's tool that reports a media file's streams and format.
- **Container vs codec**: the file format holding streams (MP4, MKV, WebM)
  vs the compression of each stream (H.264, VP9, AAC).
- **Display rotation / display matrix**: metadata telling players to rotate
  the picture (how phones store portrait video).
- **`context.WithCancelCause` / `context.Cause`**: cancel a context with a
  reason / read that reason.
- **`context.AfterFunc`**: run a function when a context is done.
- **panic / recover**: Go's crash mechanism / catching it in a deferred function.
- **Named return value**: a function result with a name, settable from a defer.
- **Method value**: `obj.Method` without calling it, usable as a function.
- **`text/tabwriter`**: aligns columns in terminal output.


## Transcoding and HLS output (M4)
- **Transcoding**: decoding one compressed video and encoding it again
  (here: any upload → H.264).
- **Rendition**: one encoded copy at one size and bitrate (e.g. 720p).
- **Ladder / rung**: the set of renditions / one of them.
- **"720p"**: 720 pixels on the shorter side; "p" = progressive (whole frames).
- **Upscaling**: enlarging a video beyond its source size; adds bytes, not detail.
- **Aspect ratio**: width ÷ height (16:9 for most landscape video).
- **Chroma subsampling 4:2:0 / yuv420p**: colour stored at half resolution
  in both directions; the format every browser decodes; needs even sizes.
- **Keyframe (I-frame)**: a frame stored whole; decoding can only start at one.
- **GOP (group of pictures)**: a keyframe and the frames that depend on it.
- **Scene-cut keyframe**: an extra keyframe the encoder adds at a hard cut
  (disabled with `-sc_threshold 0` so renditions stay aligned).
- **Segment alignment**: segment N covers the same time span in every
  rendition; required for seamless quality switching.
- **CRF (constant rate factor)**: x264's constant-quality mode (lower =
  better; 23 default).
- **VBV / `-maxrate` / `-bufsize`**: a cap on the bitrate averaged over a
  buffer window; CRF + VBV = "capped quality".
- **Preset (`veryfast`)**: x264's speed vs compression trade-off.
- **H.264 profile / level**: feature set (Baseline, Main, High) / limit on
  decoding work (3.1 ≈ 720p30, 4.0 ≈ 1080p30).
- **AAC-LC**: the common AAC audio profile (`mp4a.40.2`).
- **Codec string (RFC 6381)**: `avc1.64001f` = H.264 High, level 3.1.
- **Filter graph (`-filter_complex`)**: FFmpeg's text description of a
  processing pipeline; `split` duplicates frames to several outputs.
- **Media playlist / master (multivariant) playlist**: the list of one
  rendition's segments / the list of renditions.
- **`#EXTINF`**: a segment's duration in a media playlist.
- **BANDWIDTH / AVERAGE-BANDWIDTH**: peak / average bits per second of a
  rendition, including audio and container overhead.
- **VOD playlist**: complete, ends with `#EXT-X-ENDLIST`; seekable.
- **MPEG-TS overhead**: fixed per-segment container bytes (tables, headers);
  why tiny segments show inflated bitrates.
- **Poster**: the still image shown before playback.
- **Sprite sheet**: many thumbnails in one image; **thumbnail VTT**: WebVTT
  cues mapping time ranges to `sprite.jpg#xywh=x,y,w,h` rectangles.
- **Media fragment (`#xywh=`)**: URL suffix selecting part of a resource.
- **Cache-Control `max-age` / `immutable`**: how long a cache may reuse a
  response / "never changes, don't revalidate".
- **Content-Type**: the media type of a response (`video/mp2t`,
  `application/vnd.apple.mpegurl`).
- **errgroup**: Go helper to run goroutines, cap their number, and stop at
  the first error.
- **`context.WithTimeoutCause`**: a timeout that cancels with your own error,
  readable with `context.Cause`.
- **Schema drift**: code expecting a newer database schema than the one it
  runs against (guarded by `CheckSchema`).
- **Pure function**: same inputs → same output, no side effects; easy to test.

## Playback and delivery (M5)
- **ABR (adaptive bitrate)**: the player picks the rendition for each next
  segment from its bandwidth estimate (the projectionist switching reels).
- **Bandwidth estimate (EWMA)**: hls.js's moving average of download speed;
  older samples fade gradually, and each sample is weighted by its download time.
- **Level**: hls.js's name for a rendition (`hls.levels[i]`).
- **Loading level vs playing level**: the rendition being downloaded (ABR's
  latest decision, `FRAG_LOADING`) vs the one on screen (`FRAG_CHANGED`),
  which lags by the buffer.
- **Buffer ahead**: seconds downloaded but not yet played. Ours is capped
  at 60 s (`maxMaxBufferLength`).
- **Rebuffering / stall**: playback stops because the buffer ran dry
  (`waiting` event). The key quality-of-experience metric.
- **`capLevelToPlayerSize`**: never choose a rendition wider than the
  player (times the pixel density).
- **`nextLevel` / `currentLevel`**: switch at the next segment (smooth) /
  immediately with a buffer flush (stall).
- **MSE (Media Source Extensions)**: the browser API that lets JavaScript
  feed video bytes to `<video>`; what hls.js needs.
- **Native HLS**: the browser plays `.m3u8` itself (Safari, older iPhones);
  no access to levels.
- **Media origin / `MEDIA_BASE_URL`**: the host videos are fetched from (the
  CDN), separate from the web app and the API.
- **Reverse proxy cache / edge**: a server between viewers and storage that
  keeps copies (our nginx `edge`; Cloudflare in production).
- **Cache key**: what makes two requests "the same file" (we use the path only).
- **HIT / MISS**: served from the cache / fetched from the origin.
- **Request collapsing (`proxy_cache_lock`)**: concurrent misses for one
  file make a single origin request.
- **Negative caching**: briefly caching 404s so broken links don't hammer storage.
- **CORS**: browser rule that scripts may read cross-origin responses only
  if the server allows it (`Access-Control-Allow-Origin`);
  `Access-Control-Expose-Headers` lets scripts read extra headers.
- **Anonymous read policy**: MinIO/S3 bucket rule letting anyone GET objects
  under a prefix (`videos/` only).
- **WebVTT thumbnails / `#xywh`**: a timed list mapping time ranges to
  rectangles of the sprite image.
- **Network emulation (CDP)**: Chrome DevTools shaping one browser's
  requests to a given speed and latency; not a real network.
- **`next/dynamic` with `ssr: false`**: load a component only in the
  browser, in its own JavaScript chunk.

## Product frontend (M6)
- **Keyset (cursor) pagination**: next page = "rows after the last one I
  saw" (`WHERE (published_at, id) < (cursor)`), using an index. No skipped
  or repeated rows when new ones arrive; constant cost per page.
- **OFFSET pagination**: "skip N rows". Reads and discards N rows; shifts
  when rows are inserted. What we avoid.
- **Cursor**: an opaque token marking where a page ended (ours: base64url
  of "publish time|id"). Opaque means clients do not parse it; it is not
  secret.
- **Tie-breaker**: a unique column (id) added to a sort so the order is
  total and a cursor position is unambiguous.
- **Row comparison** `(a, b) < (x, y)`: lexicographic comparison in SQL.
- **limit+1**: fetch one extra row to know whether a next page exists.
- **Partial / composite index**: an index over some rows only (`WHERE
  status = 'ready'`) / over several columns in a given order.
- **Failure reason vs last error**: `videos.failure_reason` is written for
  the creator; `jobs.last_error` is the raw error for operators and never
  leaves the server.
- **Clock domains**: timestamps from different machines (database, worker,
  browser) disagree slightly; only subtract times from the same clock.
  `serverTime` in the pipeline response lets the browser avoid its own clock.
- **Polling**: the client asks again on a timer (2 s). Simple, works
  through any proxy/CDN, slight delay and some wasted requests.
- **SSE (Server-Sent Events) / WebSocket**: the server pushes updates over
  a long-lived connection. Fresher, but more moving parts (connection
  limits, proxies, reconnects). ADR 0026 explains why we poll.
- **`setTimeout` chain vs `setInterval`**: scheduling the next poll after
  each answer prevents requests from piling up when responses are slow.
- **Terminal state**: a status that never changes again (ready, failed,
  removed, abandoned); polling stops there.
- **React context**: a value provided high in the component tree and read
  anywhere below (`useContext`), e.g. the logged-in user.
- **Custom hook**: a reusable `useSomething()` function built from React
  hooks (`useApi`, `useCardPages`, `useNow`).
- **Pure render**: a component must give the same output for the same
  props/state; reading the clock during render breaks this (hence `useNow`).
- **Race guard / stale response**: ignoring an answer that arrives after
  the user moved on (`let current = true` + cleanup).
- **Client-side data fetching**: the page loads in the browser, then
  fetches its data (shows skeletons meanwhile). The alternative is server
  rendering, which helps SEO and first paint.
- **Skeleton**: a grey placeholder shaped like the content that is loading.
- **Empty / error / loading states**: what a list shows with no data, on
  failure, and while waiting. Never a blank area.
- **Responsive breakpoints**: widths where the layout changes (Tailwind
  `sm` 640 px, `lg` 1024 px, `xl` 1280 px; mobile first).
- **Layout shift**: content jumping as images load; avoided with reserved
  space (`aspect-video`).
- **Viewport meta tag**: tells phones to render at device width.
- **Dynamic route segment**: a folder like `[id]` matching any value.
- **Device emulation**: a desktop browser imitating a phone's screen, pixel
  ratio and touch (Playwright `devices["iPhone 13"]`).

## Views and analytics (M7)
- **Watch session**: a server-side record (the ticket) of one viewer
  watching one video, created when playback starts; heartbeats are added
  to it. Bound to its viewer and video; expires after 30 idle minutes.
- **Heartbeat**: a small report every 10 s (and on pause, end, leaving):
  "I played this many ms and reached these parts".
- **Credit capping**: the server credits at most the real time since the
  last heartbeat + 2 s slack, and at most 60 s, whatever the client claims.
  You can't watch faster than real time.
- **View threshold**: 30 s of credited watching, or half the video if
  shorter.
- **Viewer id**: `u:<user id>` when logged in, else `a:<sf_viewer cookie>`
  (random, HttpOnly).
- **De-duplication (`SET NX EX`)**: "set this key only if it doesn't exist,
  with an expiry". The first view per viewer per video per 24 h sets it;
  later ones find it already there.
- **Per-IP cap**: at most 20 views per video per day from one IP, so
  clearing cookies doesn't make unlimited views.
- **Pseudonymisation with a daily salt**: storing `sha256(salt | ip)`
  instead of the IP. The salt is random per day and expires, so hashes
  can't be linked across days or reversed by trying all IPs.
- **Lua script in Redis**: runs atomically (nothing else runs in between),
  so check-then-update logic has no race. One round trip per heartbeat.
- **`HSETNX`**: set a hash field only if missing; used so each session
  counts each retention bucket once.
- **Write-behind / batching**: counts collect in Redis and are written to
  Postgres in batches every 10 s, instead of one row update per heartbeat
  (which would make one hot video's row a lock hotspot).
- **Dirty set**: a Redis set of "day|video" members that have pending
  counts; the flusher's to-do list.
- **`SPOP`**: remove and return random members of a set. Each pending
  count goes to exactly one flusher, even with many API instances.
- **`MULTI` / transaction in Redis**: queue several commands and run them
  together (here: read and delete each pending hash).
- **Compensating restore**: if the Postgres write fails, add the counts
  back to Redis (`HINCRBY`), so they're retried rather than lost.
- **Crash window**: the moment between taking counts out of Redis and the
  Postgres commit. A crash there loses at most one batch. Accepted
  (documented in ADR 0027) instead of a heavier exactly-once design.
- **At-most-once vs at-least-once vs exactly-once**: lose rarely but never
  double / double rarely but never lose / neither (needs idempotent writes
  or a shared transaction). Our flush is at-most-once in a crash, and
  loses nothing on ordinary DB errors.
- **Upsert** (`INSERT ... ON CONFLICT DO UPDATE`): add to an existing row
  or create it.
- **`unnest` batch insert**: send parallel arrays and expand them to rows,
  one statement for many rows.
- **Time decay / half-life**: trending score = views × 0.5^(age in days /
  2). A view loses half its weight every 2 days.
- **Audience retention curve**: share of sessions still watching at each
  5% of the video.
- **`generate_series` zero-fill**: produce a row for every day in a range
  and LEFT JOIN the data, so missing days show as 0.
- **UTC day**: counts are filed by the UTC date they happened, the same on
  every server and in every query.
- **Stat tile**: a headline number with a label, instead of a one-bar chart.
- **Table view**: the chart's numbers as a table, for screen readers,
  colour-vision differences and copying.
- **ResizeObserver**: browser API that reports an element's size changes;
  charts draw at the real width.
- **Hit target**: the area that reacts to the pointer; larger than a thin
  mark so it is easy to hover.
- **`keepalive` fetch**: a request allowed to finish after the page unloads.
- **Page Visibility API** (`visibilitychange`, `document.visibilityState`):
  tells you when the tab is hidden; the reliable "user left" signal on
  phones.
- **`performance.now()`**: a monotonic millisecond clock, unaffected by
  changes to the computer's time.

## Observability (M8)
- **Observability**: being able to answer "what is the system doing and
  why?" from the outside, using logs, metrics and traces.
- **Logs / metrics / traces**: what happened (one line per event), how
  much and how fast (numbers over time), and one request's path through
  every process (a timeline).
- **Span**: one timed piece of work with a name, start, end, attributes,
  status and a parent. **Trace**: the tree of spans sharing a trace id.
  Film studio: the job sheet (trace) and the times written on it (spans).
- **Trace id / span id**: 16-byte and 8-byte random ids, written as 32 and
  16 hex characters.
- **Root span**: a span with no parent; starts a trace.
- **Span kind**: server (handling a request), client (making one),
  producer (putting a message on a queue: "enqueue transcode"), consumer
  (handling it: "process transcode"), internal.
- **Span link**: a reference to another trace without being its child (our
  API links to a browser's trace instead of joining it).
- **Span status / RecordError**: marks a span as failed and attaches the
  error as an event.
- **Context propagation**: carrying the trace id and parent span id across
  a process boundary (an HTTP header, a queue message, our job row).
- **W3C Trace Context / `traceparent`**: the standard header,
  `00-<trace id>-<parent span id>-<flags>`; flag `01` = sampled.
- **Carrier**: whatever holds the propagated text (header map, jsonb map).
- **Public endpoint (tracing)**: do not trust a caller's trace context as
  parent; start a new trace and link to it.
- **OpenTelemetry (OTel)**: the vendor-neutral standard and SDKs for
  traces, metrics and logs.
- **TracerProvider / Tracer**: the factory for spans; the global default
  is a no-op until one is installed.
- **OTLP**: OpenTelemetry's wire protocol (here over HTTP on :4318).
- **Exporter**: sends finished spans to a backend.
- **Batch span processor**: queues finished spans in memory and sends them
  in the background; drops new spans when full instead of blocking.
- **Sampling**: deciding which traces to keep. **Head sampling** decides
  at the start; **parent-based** follows the parent's decision; a ratio
  sampler keeps a fraction. **Tail sampling** decides after the trace
  ends (needs a collector).
- **Resource / service.name**: attributes describing the process that made
  the spans.
- **Instrumentation library**: a package that adds spans to a library you
  use (otelhttp, otelpgx, otelaws, redisotel).
- **Back-dated span**: a span started with an explicit past timestamp
  (our "queue wait").
- **Jaeger**: an open-source trace backend and UI.
- **Prometheus**: a time-series database that **pulls** (scrapes)
  `/metrics` from targets on an interval.
- **Scrape / target / job (Prometheus)**: one fetch of `/metrics`; an
  address to fetch; a named group of targets. `up` = 1 if the last scrape
  worked.
- **Time series**: one metric name plus one set of label values, with its
  samples over time.
- **Counter**: only goes up (resets on restart). **Gauge**: goes up and
  down. **Histogram**: counts observations into buckets, plus sum and
  count.
- **Buckets / `le`**: a histogram's upper bounds ("less or equal");
  quantiles can only be as precise as the buckets.
- **Quantile / percentile (p50, p95)**: the value below which 50% / 95% of
  observations fall.
- **PromQL**: Prometheus's query language. `rate(x[5m])`: per-second
  increase over 5 minutes; `increase(x[1h])`: total increase over an hour;
  `histogram_quantile(0.95, sum by (le) (rate(x_bucket[5m])))`: p95;
  `sum by`, `max`, `topk`.
- **Label / cardinality / cardinality explosion**: a dimension on a
  metric; the number of distinct series; what happens with an unbounded
  label like a user or video id.
- **Collector (Prometheus)**: code that produces metric values at scrape
  time (our queue gauges read from Postgres).
- **Registry**: the set of metrics one `/metrics` endpoint exposes.
- **RED metrics**: Rate, Errors, Duration, the three numbers to watch for
  any request-handling service.
- **Grafana**: dashboards over Prometheus, Jaeger and other sources.
  **Provisioning**: Grafana's data sources and dashboards defined in files.
- **Stat panel vs time series panel**: one current number vs a graph.
- **Compose profile**: optional services started only with `--profile`.
- **Presence / heartbeat table**: alive = refreshed recently; a crash just
  stops the refreshes.
- **Thundering herd / cache stampede**: many callers refreshing the same
  expired cache at once; avoided by letting one refresh while others wait.
- **Log correlation**: `trace_id` on log lines, to go from a log line to
  its trace.
- **System / status page**: a public page with the platform's live
  numbers. Ours: the lobby board.

## Load testing (M9)
- **Load test**: sending simulated traffic to see how a system behaves as
  load grows. Ours: rehearsal screenings with cardboard customers.
- **k6**: the load-testing tool; scripts in JavaScript, run by a Go binary.
- **VU (virtual user)**: one k6 worker running the script's function.
- **Iteration**: one run of the script's function by a VU.
- **Open model** (`constant-arrival-rate`): new requests arrive at a fixed
  rate whether or not earlier ones finished, like independent visitors.
- **Closed model** (fixed VUs): each user waits for an answer before the
  next request, so throughput drops when the server slows and overload is
  hidden. Fine for viewers, who really do wait for each segment.
- **Coordinated omission**: the measuring error a closed model makes: the
  slow moments send fewer requests, so they are under-counted.
- **Offered vs achieved rate**: what k6 tried to send vs what it managed.
- **Dropped iterations**: requests k6 could not start on time because all
  its VUs were busy waiting: the server has fallen behind.
- **p50 / p95 / p99**: the latency that 50% / 95% / 99% of requests beat.
  Tail percentiles show what the unluckiest users see.
- **Throughput**: work done per second (requests/s, jobs/s).
- **Saturation / knee**: the load where latency stops being flat and climbs
  steeply because a resource is fully used and requests queue for it.
- **Bottleneck**: the one resource that limits the whole system; fixing
  anything else does not help.
- **Little's law**: requests in the system = arrival rate x time in the
  system. 1,000 requests/s at 2 ms means about 2 requests in flight; at 2 s,
  2,000, which is why k6 runs out of VUs.
- **Cost per request**: CPU time divided by requests; unlike latency, it
  does not depend on how busy the machine is. Found M9's bottleneck.
- **CPU time vs wall time**: time a process actually ran on a CPU vs time
  on the clock (`/proc/<pid>/stat`, clock ticks).
- **Connection pool**: a fixed set of open database connections shared by
  requests; when all are busy, requests wait. pgxpool default: max(4, CPUs).
- **EXPLAIN / EXPLAIN ANALYZE**: Postgres's plan for a query; with ANALYZE
  it runs it and shows real rows and times per step. **BUFFERS**: 8 KiB
  pages touched.
- **Seq Scan**: reading a whole table. **Index Scan**: following an index.
- **Sort / Incremental Sort / top-N heapsort**: sorting steps; a sort over
  thousands of rows to return 12 is the smell.
- **Index matches ORDER BY**: if the index has exactly the ORDER BY columns,
  `ORDER BY ... LIMIT n` reads n rows and stops.
- **Ties**: equal sort keys; rows inserted in one transaction share `now()`.
- **Plan test**: a test that checks `EXPLAIN` output, guarding performance.
- **UNION ALL**: concatenates query results, no de-duplication, no
  promised order.
- **TTL cache**: keep a value for a fixed time, then refresh.
- **Cache hit rate**: share of requests answered from a cache
  (`X-Cache-Status: HIT` at the edge).
- **Fixture data**: fake rows made for tests. **Data shape**: how values
  are spread; plans and benchmarks depend on it (the seeder bug).
- **RFC 2544 / 198.18.0.0/15**: an IP range reserved for benchmarking; our
  fake client addresses.
- **Go benchmark**: `func BenchmarkX(b *testing.B)`, run with `go test
  -bench`; `-benchtime 10000x` fixes the count; `testing.TB` is what tests
  and benchmarks share.
- **Warm-up**: the first seconds of a run (cold caches, new connections),
  left out of measurements.
