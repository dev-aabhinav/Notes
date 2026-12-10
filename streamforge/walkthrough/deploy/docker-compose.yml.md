# `deploy/docker-compose.yml`

## What it is for
Starts the **stateful** services the backend needs, on your laptop, with one
command:
```bash
docker compose -f deploy/docker-compose.yml --env-file .env up -d
```
- **Postgres**: the source of truth (and the job queue from M3).
- **Redis**: counters and rate limits (from M7).
- **MinIO**: S3-compatible object storage standing in for Cloudflare R2: the
  **vault** in the film-studio analogy.

The Go API, worker and web app run directly on the host (`go run`, `npm run
dev`) for fast edit-and-reload. Dockerfiles for them arrive in M11.

## Docker Compose basics (first appearance)
- An **image** is a packaged filesystem + startup command (e.g.
  `postgres:17-alpine`). A **container** is a running instance of an image.
- `services:` lists containers; each gets a DNS name equal to its service name
  on a private network, so containers reach each other as `minio:9000`.
- `ports: "HOST:CONTAINER"` publishes a container port on your machine.
- `volumes:` with a name (e.g. `pgdata:`) is a Docker-managed disk that
  survives `docker compose down`; `down -v` deletes it (fresh database).
- `${VAR:-default}`: take `VAR` from the environment or `.env`, else default.
  So `docker compose up` works with no `.env` at all.
- `$${VAR}` (double dollar): escapes Compose's own substitution, so the `$`
  reaches the container's shell and is expanded *inside* the container.
- `name: streamforge`: prefix for container, network and volume names.

## Services, block by block

### postgres
- `postgres:17-alpine`: Postgres 17 on Alpine Linux (a small base image).
- `POSTGRES_USER/PASSWORD/DB` are read by the image's entrypoint on first start
  to create the user and database. Changing them later has no effect on an
  existing volume (delete the volume to re-initialise).
- `healthcheck: pg_isready`: Docker runs it every 2 s; the container shows
  `healthy` once Postgres accepts connections. Later services (or tests) can
  wait for `service_healthy` instead of sleeping and hoping.

### redis
- `--appendonly yes`: **AOF persistence**: Redis appends every write to a log
  file and replays it on restart. Without it, view counts not yet flushed to
  Postgres would vanish on a Redis restart (ADR 0012).
- Healthcheck: `redis-cli ping` returns `PONG`.

### minio
- Image `chainguard/minio:latest`. Why not `minio/minio`? In 2025 MinIO stopped
  publishing its community images to Docker Hub (the repository no longer
  exists; checked 2026-12-10). Chainguard rebuilds MinIO from source daily and
  publishes it free, but only the `latest` tag is free, so we cannot pin a
  version (ADR 0006 records this).
- `server /data --console-address :9001`: serve buckets from `/data`, S3 API on
  9000, web console on 9001.
- `MINIO_ROOT_USER/PASSWORD` = the access key and secret the code uses
  (`S3_ACCESS_KEY`/`S3_SECRET_KEY`), local-only values.
- No healthcheck: the image is minimal (no shell or curl). `minio-init` copes
  by retrying instead.

### minio-init (one-shot)
```yaml
image: chainguard/minio-client:latest
environment:
  MC_HOST_local: http://KEY:SECRET@minio:9000
command: ["mb", "--ignore-existing", "local/streamforge"]
restart: on-failure
```
- `mc` is MinIO's command-line client. `mb` = make bucket.
- The image has **no shell**, so `mc alias set ...` in a script was impossible
  (the first attempt failed with `stat /bin/sh: no such file`). Instead,
  `MC_HOST_<alias>` is an environment variable `mc` reads to define an alias
  (`local`) with credentials embedded in the URL.
- `--ignore-existing`: **idempotent**: running it twice is harmless. The same
  idea is central to the job pipeline later.
- `restart: on-failure`: if MinIO is not ready yet, `mc` exits non-zero and
  Docker re-runs it until it succeeds once; then it exits 0 and stays stopped.
  This replaces a "wait-for" script.
- In production the R2 bucket is created once by hand (DEPLOYMENT.md, M11).

## How it was verified (M0)
`docker compose up -d` → postgres `healthy`, redis `healthy`, minio up,
minio-init "Bucket created successfully `local/streamforge`" and exited 0;
`psql select version()` → PostgreSQL 17.12; `redis-cli ping` → PONG.

## M5 changes

### `minio-policy` (one-shot)
Runs the MinIO client once: `mc anonymous set download
local/<bucket>/videos`. Anyone may **read** objects under `videos/`; nothing
else is public (originals stay private; writes always need credentials).
`restart: on-failure` retries until MinIO and the bucket exist (same trick
as `minio-init`).

Why needed if the edge sits in front? The edge fetches from MinIO without
credentials, like a CDN pulling from a public origin. Making only `videos/`
readable keeps the edge config simple, and it is the same shape as production.

### `edge` (nginx 1.29-alpine)
The local CDN stand-in (see `deploy/edge/default.conf.template.md`). The
template is mounted into `/etc/nginx/templates/`, where the official image
fills `${S3_BUCKET}` at start-up. Port `${EDGE_PORT:-8081}`. Its cache lives
inside the container, so `--force-recreate edge` empties it.

What would break if removed: without `minio-policy`, the edge gets 403 for
every segment; without `edge`, `MEDIA_BASE_URL` points at nothing.

## M8 changes
Three services under the **compose profile `observability`** (started only
with `--profile observability`, so the everyday stack stays light):
- `prometheus` (prom/prometheus:v3.16.0, :9090): mounts
  `observability/prometheus.yml`, keeps 7 days in the `promdata` volume,
  and has `extra_hosts: host.docker.internal:host-gateway` so it can reach
  the API and worker running on the host (Linux needs that line).
- `jaeger` (jaegertracing/jaeger:2.23.0): UI on :16686, OTLP over HTTP on
  :4318; in-memory, so traces vanish on restart.
- `grafana` (grafana/grafana:13.3.3, on :3001 because the web app has
  3000): provisioning and dashboards mounted read-only, **anonymous Viewer**
  access (local only), admin password from `GRAFANA_ADMIN_PASSWORD`,
  telemetry to Grafana Labs turned off, the StreamForge dashboard as home.
- Concept: **compose profiles** = optional groups of services.
