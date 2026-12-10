# `deploy/edge/default.conf.template`

## What this file is for (plain English first)
This is the **local cinema** for development. In production, Cloudflare's
edge servers (the local cinemas in every city) keep copies of our reels so
viewers don't all drive to the vault. Locally there is no Cloudflare, so
an nginx container plays that role: it sits between the browser and MinIO
(the vault), keeps a copy of every reel it has fetched, and serves later
requests from that copy.

Why bother locally? It lets us **test the cache headers, CORS and the
"only videos/ is public" rule before deploying**. Without it, development
would point the browser straight at MinIO and none of that would be
exercised.

```mermaid
sequenceDiagram
    participant B1 as Viewer 1
    participant B2 as Viewer 2
    participant E as edge (nginx cache)
    participant M as MinIO (vault)
    B1->>E: GET /videos/id/hls/720p/seg_3.ts
    E->>M: cache MISS → fetch
    M-->>E: bytes + Cache-Control: immutable, 1 year
    E-->>B1: bytes, X-Cache-Status: MISS
    B2->>E: GET same segment
    E-->>B2: from disk, X-Cache-Status: HIT
```

## Concepts introduced here
- **Reverse proxy**: a server that receives requests and forwards them to
  another server (the "upstream"), returning its answer.
- **Proxy cache**: a reverse proxy that keeps copies of answers.
  `proxy_cache_path` says where on disk and how big.
- **Cache key**: what makes two requests "the same file". Here `$uri` (the
  path only, query string ignored).
- **Cache HIT / MISS**: served from the copy / had to fetch from upstream.
- **Request collapsing (`proxy_cache_lock`)**: when many requests for the
  same uncached file arrive together, only one goes upstream; the rest wait
  for it. Prevents a "thundering herd" on storage when a new video goes
  viral.
- **Stale-while-error (`proxy_cache_use_stale`)**: if storage fails, keep
  serving the old copy.
- **Negative caching**: remembering a 404 briefly so a broken link can't
  hammer storage.
- **CORS** (cross-origin resource sharing): browsers stop JavaScript on
  `localhost:3000` reading responses from `localhost:8081` unless the
  response says it's allowed (`Access-Control-Allow-Origin`). hls.js
  downloads segments with XHR, so it needs this. `Access-Control-Expose-Headers`
  lets JavaScript read extra headers (our `X-Cache-Status`).
- **envsubst templates**: the official nginx image replaces
  `${ENV_VARS}` in `*.template` files at start-up. nginx's own `$uri`
  isn't an environment variable, so it is left alone.

## Block by block
- `proxy_cache_path ... keys_zone=media:10m max_size=2g inactive=7d`: 10 MB
  of RAM for keys (about 80,000 files), 2 GB of disk, evict files unused for
  7 days. `use_temp_path=off` writes directly into the cache directory
  (avoids a copy).
- `log_format edge`: each line has `cache=HIT|MISS`, so hit rates can be
  counted from the logs.
- `server_tokens off`: don't advertise the nginx version (less help for
  attackers).
- `location /videos/`: **the only public path**. `location /` returns 404, so
  `/originals/...` (raw uploads) is unreachable through the edge.
- `limit_except GET { deny all; }`: GET and HEAD only. Viewers never write.
- `proxy_pass http://minio:9000/${S3_BUCKET}/videos/`: maps
  `/videos/X` to the bucket's `videos/X`. `minio` is the Compose service name.
- `proxy_http_version 1.1` + empty `Connection`: keep-alive to MinIO.
- `proxy_set_header Origin ""`: MinIO would otherwise add its own CORS
  headers, duplicating ours, which browsers reject.
- `proxy_cache_key $uri`: `?cachebuster=1` can't force a storage fetch.
- `proxy_cache_lock on; proxy_cache_lock_timeout 10s;`: request collapsing.
- `proxy_cache_use_stale error timeout http_500...`: storage down → serve stale.
- `proxy_cache_valid 403 404 10s`: negative caching. **There is no rule for
  200**: nginx then uses the object's own `Cache-Control` (a year for
  segments, 5 minutes for the master, set by the worker in M4). That is the
  point: the headers we set are what controls caching, exactly as with a CDN.
- `proxy_ignore_headers Vary` / `proxy_hide_header Vary`: MinIO sends
  `Vary: Origin`, which would split the cache per website origin for
  identical bytes.
- Hiding the `x-amz-*` headers: storage internals are nobody's business.
- `add_header ... always`: `always` adds the header to error responses too
  (a 404 without CORS shows up in the browser as a confusing CORS error).

## How it was tested (M5)
By hand with curl (recorded in bench/results/2026-12-10-m5-watch-abr.md):
first request MISS, second HIT; correct Content-Type and Cache-Control;
ACAO `*`; missing file 404; `/originals/...` 404 through the edge; direct
anonymous MinIO access to originals 403; POST denied. Automatically in
`web/e2e/watch-abr.mjs`: a second viewer got 18 of 18 segments as HIT.

## What would break if removed
- `location /` 404: originals might become reachable if paths were changed.
- CORS headers: hls.js fails with a CORS error, so no playback.
- `Origin ""`: duplicate ACAO headers, so the browser rejects every segment.
- `proxy_cache_lock`: a burst of first viewers all hit storage at once.
- The whole file: development would skip testing caching and CORS, and the
  first time they ran would be in production.

## Production difference
Cloudflare in front of R2 replaces this file (M11). R2 public access is
per bucket, so the "only videos/" rule needs either a second bucket for
originals or a Cloudflare rule. See ADR 0025.
