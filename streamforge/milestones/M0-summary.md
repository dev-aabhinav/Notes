# M0 summary: repo setup and decisions

## What was built and why
- **Repo `dev-aabhinav/streamforge` created** on `main`, git identity set in
  streamforge and Notes. It had to be created **private**: this build
  environment can only create private repositories. Make it public in GitHub
  settings when ready.
- **Layout** (ADR 0001): `api/`, `worker/`, `pkg/`, `web/`, `deploy/`, `bench/`,
  `docs/`, one Go module at the root.
- **API skeleton**: `GET /healthz`, JSON logs, graceful shutdown on SIGTERM,
  Slowloris-safe header timeout. Why now: CI, Compose and deploy need a real
  service to work on from day one.
- **Worker skeleton**: starts, logs, stops cleanly. The job loop arrives in M3.
- **`pkg/buildinfo`**: version/commit set at build time, reported by both.
- **Web**: minimal Next.js 16 + React 19 + TypeScript + Tailwind v4 page.
- **Local infrastructure**: Docker Compose with Postgres 17, Redis 7.4 (AOF on),
  MinIO + a one-shot bucket creator.
- **CI**: GitHub Actions, two parallel jobs (Go: fmt, build, vet, golangci-lint,
  `-race` tests; web: lint, typecheck, build).
- **Docs**: 19 ADRs, first `ARCHITECTURE.md` (diagrams for upload, job,
  crash recovery, playback, state machines, storage layout, schema draft,
  queue SQL), README with honest status, MIT license.

```mermaid
flowchart LR
    subgraph repo[streamforge repo]
        API[api/ healthz] --> BI[pkg/buildinfo]
        W[worker/ idle] --> BI
        WEB[web/ Next.js page]
        DC[deploy/ compose: PG, Redis, MinIO]
        DOCS[docs/ 19 ADRs + ARCHITECTURE]
    end
    repo --> CI[GitHub Actions: go + web jobs, green]
```

## Problems hit and how they were solved (good interview stories)
1. **MinIO images are gone from Docker Hub.** `docker pull minio/minio` →
   "repository does not exist". MinIO stopped publishing community images in
   2025. Switched to `chainguard/minio` (rebuilt from source daily; only
   `latest` is free). Recorded in ADR 0006.
2. **The MinIO client image has no shell**, so the usual `sh -c "mc alias set
   ...; mc mb ..."` failed. Fixed with `MC_HOST_local` (credentials in an env
   var) and `restart: on-failure` to retry until MinIO is up.
3. **`go test ./...` tried to build a `.go` file inside `web/node_modules`.**
   Fixed with a tiny `web/go.mod` that makes `web/` a separate module.

## Verified results (run in this milestone)
| Check | Result |
|---|---|
| `go build ./...`, `go vet ./...` | pass |
| `golangci-lint run ./...` | 0 issues |
| `go test -race ./...` | 6 tests pass (api: 4, buildinfo: 2) |
| `npm run lint`, `npm run typecheck`, `npm run build` | pass; `/` pre-rendered static |
| `docker compose up -d` | postgres healthy, redis healthy, minio up, bucket created |
| API by hand | `/healthz` → `{"status":"ok","version":"dev (unknown)"}`; SIGTERM → clean exit |
| GitHub Actions on `28b6dcd` | success (both jobs) |

No performance numbers exist yet.

## Key decisions and trade-offs (details in the ADRs)
| Decision | Trade-off accepted |
|---|---|
| Go for API + workers | Two languages in the repo (Go + TS); gain: goroutines/context for orchestrating FFmpeg. |
| chi on `net/http` | One small dependency; handlers stay standard. |
| Next.js | Two origins (Vercel + Fly.io) → CORS/cookie care. |
| Postgres | Queue load shares the DB; fine at our volume, measured in M9. |
| R2 + Cloudflare CDN | Needs a custom domain for proper caching. |
| Presigned multipart upload | Server never sees bytes, so it must re-validate the real file in the worker. |
| HLS (MPEG-TS) | Many small files; CMAF deferred. |
| H.264/AAC `veryfast` | Bigger files than AV1 or slower presets; much cheaper CPU. |
| Postgres `SKIP LOCKED` queue behind an interface | Polling delay; atomic enqueue with video status. RaftMQ later. |
| Redis counters + batch flush | Counts lag by one flush interval; unflushed counts can be lost. |
| hls.js + custom controls | More UI code; full access to ABR stats. |
| Hosting: Fly.io + Neon + Upstash + R2 + Vercel | **Proposed**: five providers; re-check free tiers in M11; nothing paid without approval. |
| Email + password, argon2id, server-side sessions | No password reset (no email); instant revocation. |
| Invite codes + quotas + auto-expiry | An admin must hand out codes. |

## How to run it
```bash
git clone https://github.com/dev-aabhinav/streamforge && cd streamforge
cp .env.example .env
docker compose -f deploy/docker-compose.yml --env-file .env up -d
go test -race ./...
go run ./api            # curl localhost:8080/healthz
go run ./worker
cd web && npm install && npm run dev
```

## 10 interview questions (with model answers)

**1. Why did you build StreamForge?**
I run a YouTube channel and wanted to understand what happens between clicking
"upload" and a viewer watching in 1080p: chunked uploads, transcoding queues,
HLS packaging, adaptive bitrate and CDNs. Building a small version end to end
forced me to make each trade-off myself.

**2. Why does the browser upload directly to object storage instead of through your API?**
Video files are hundreds of MB. Through the API every byte would cross my
server twice, tying up bandwidth, memory and connections, and a deploy would
cut off uploads. With presigned multipart URLs the API only authorises each
chunk; the bytes go straight to R2. Multipart also gives resumability: after a
drop we list which parts arrived and resend only the rest.

**3. If the server never sees the file, how do you stop someone uploading a 50 GB file or a non-video?**
Three layers: the API checks the declared size and type before creating the
upload and limits how many parts it will sign; storage enforces the presigned
part size; and the worker runs `ffprobe` on the real file and rejects it if
the duration, resolution or codec are invalid or over the limits. The client is
never trusted.

**4. Why use Postgres as a job queue instead of Kafka or RabbitMQ?**
My volume is a few jobs per minute, and Postgres is already the source of
truth. With `SELECT ... FOR UPDATE SKIP LOCKED`, many workers can poll without
blocking each other or claiming the same job, and enqueueing commits in the
same transaction as the video status change, so a video can never be
"uploaded" with no job. It sits behind a `Queue` interface, so a broker can
replace it when load justifies it.

**5. What does `SKIP LOCKED` actually do?**
`FOR UPDATE` locks the selected rows until the transaction ends. Normally a
second transaction selecting the same row waits for that lock. `SKIP LOCKED`
makes it skip locked rows and take the next available one. So N workers
running the same claim query each get a different job immediately.

**6. What happens if a worker crashes halfway through transcoding?**
A claimed job has a `locked_until` lease that the worker extends with
heartbeats. If the worker dies, heartbeats stop, the lease expires, and the
claim query also picks running jobs whose lease has passed. Outputs go to
deterministic keys and the final status update is one transaction, so
re-running is safe (idempotent). After max attempts the job goes to a
dead-letter state.

**7. Why HLS and not just MP4 files?**
A single MP4 cannot change quality mid-playback; a viewer on a slow network
just stalls. HLS cuts each rendition into ~4-second segments with playlists,
so the player can switch rendition at any segment boundary based on measured
bandwidth. It is plain static files, so a CDN caches it, and Safari plays it
natively; hls.js covers other browsers.

**8. Why R2 over S3?**
A video platform's main cost is bandwidth out to viewers. R2 has zero egress
fees and speaks the S3 API, so I keep standard tooling (the AWS SDK, presigned
URLs, multipart) and run MinIO locally with the same code. The free tier (10 GB,
1M writes, 10M reads per month) fits a demo with auto-expiring videos.

**9. How does your API shut down without dropping requests?**
It listens for SIGTERM via `signal.NotifyContext`, then calls
`http.Server.Shutdown` with a fresh 10-second timeout context: it stops
accepting connections and waits for in-flight requests. I also treat
`http.ErrServerClosed` as the normal exit, and set `ReadHeaderTimeout` against
Slowloris.

**10. Why sessions in a cookie rather than a JWT?**
The token is random, stored hashed in Postgres, and sent in an HttpOnly,
SameSite=Lax cookie, so scripts cannot steal it and a DB leak does not expose
usable sessions. Logout deletes the row and takes effect instantly; a JWT is
valid until it expires unless you add a server-side blocklist, which is a
session table again. Passwords are hashed with argon2id.

## 5 teach-back questions for you (answer in chat)
1. In `api/main.go`, why does `srv.Shutdown` get a *new* `context.Background()`
   with a timeout instead of the `ctx` from `signal.NotifyContext`? What would
   happen with `ctx`?
2. Walk me through what happens, step by step, when a browser uploads a 400 MB
   video with presigned multipart upload, and the Wi-Fi drops at 60%.
3. Why did we make `Version` and `Commit` in `pkg/buildinfo` variables and not
   constants?
4. Explain, using the film-studio analogy and then technically, why HLS segment
   files can be cached by the CDN for a year but the playlists cannot always be.
5. Give two reasons we put the job queue in Postgres for now, and one situation
   where you would switch to a dedicated broker.
