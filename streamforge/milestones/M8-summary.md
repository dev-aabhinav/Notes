# M8 summary: metrics, dashboards, tracing and the system page

## What was built and why
In film-studio terms: every film now gets a **job sheet with a reference
number** (a trace). The front desk opens it when the director hands the
film in, writes the number on the card it pins to the to-do board, and the
editor who picks up the card **continues the same sheet**: how long the card
sat on the board, then each step of the edit (download, probe, encode,
thumbnails, upload, publish), down to every trip to the vault (S3) and every
look at the records (SQL). The studio manager gets a **wall of gauges**
(Prometheus and Grafana), and the lobby gets a **public board** (`/system`)
showing how busy the studio is.

Built:
1. **`pkg/telemetry`**: tracing setup from the standard `OTEL_*` variables
   (off without an endpoint), a carrier that writes the W3C `traceparent`
   into a map and back, a log handler that adds `trace_id`/`span_id`, the
   Prometheus registry and a `/metrics` server on its own port.
2. **Trace through the queue** (migration 00007): `CompleteUpload` starts an
   `enqueue transcode` producer span and saves its context in
   `jobs.trace_context` in the same transaction. The claim returns it with
   `Waited` (`now() - run_at`, database clock). The worker adds a back-dated
   `queue wait` span and a `process transcode` consumer span; each pipeline
   step is a span. Replay clears the context.
3. **Library spans**: otelhttp (API requests; public endpoint; named by route
   pattern; health checks skipped), otelpgx (SQL, named "UPDATE jobs", no
   parameters, no pool-acquire spans), otelaws (S3, not presigning),
   redisotel (Redis).
4. **Metrics**: HTTP requests and latency by route pattern; views
   (heartbeats, counted, flushes, lost); worker jobs by kind and outcome,
   job duration, queue wait, in progress, reaped; pipeline step durations;
   processing and video seconds; queue gauges read from Postgres at scrape
   time; Go runtime and process.
5. **Worker presence** (`workers` table): refreshed every 10 s and when a job
   starts or ends; active = seen in the last 30 s; removed on clean exit.
6. **`GET /api/system`** (aggregates only, cached 5 s) and the **`/system`
   page**: right now (waiting, processing, active workers and busy slots,
   failed), recently (finished last hour, average queue wait, processing time
   per minute of video, CDN hit rate "not available yet"), jobs per minute
   for an hour. Polls only while the tab is visible.
7. **Local stack**: compose profile `observability` with Prometheus, Jaeger
   2 and Grafana (provisioned data sources and a 24-panel dashboard).
8. **Browser e2e** `web/e2e/system-observability.mjs`: 17 checks, and the
   trace's timing breakdown.

```mermaid
flowchart LR
  B[Browser upload complete] --> API
  subgraph API
    R[request span] --> E[enqueue span]
  end
  E -- "traceparent in jobs row" --> DB[(Postgres)]
  DB -- claim + waited --> W
  subgraph W[Worker]
    Q[queue wait] 
    P[process transcode] --> S[download, probe, encode,<br/>thumbnails, upload, publish]
  end
  API & W -- OTLP --> J[Jaeger]
  Prom[Prometheus] -- scrape --> API & W
  G[Grafana] --> Prom & J
  DB --> Sys["/system page"]
```

## Problems hit and how they were solved
1. **A Postgres queue has no message headers to carry a trace.** Solution:
   a `trace_context` jsonb column written in the same transaction as the
   job. The worker extracts it, so its spans are children of the API's.
2. **Two clocks.** Queue wait = claim time minus due time, but the worker's
   and database's clocks differ. Solution: compute `now() - run_at` inside
   the claim statement; the worker back-dates the wait span by that amount.
3. **API spans were named "POST /api/uploads/*".** otelhttp names the span
   from `r.Pattern`, which chi only partly fills on that request. Solution:
   `observeRequests` sets `r.Pattern` to chi's full route pattern before
   returning.
4. **Noisy, useless SQL spans** ("pool.acquire" for every query, and names
   like "SELECT"). Solution: acquire spans off, and `store.SpanName` (verb +
   first table, CTE-aware). `TestSpanName`.
5. **The encode time limit vanished** when steps became spans (the step
   context was derived from a stored context, not the caller's). Solution:
   `tracker.step(ctx, name)` derives from the caller's ctx.
6. **The worker disappeared from the system page while still finishing a
   job** during shutdown. Solution: presence runs on its own context,
   stopped only after the runner has returned.
7. **API and worker fought over one `METRICS_ADDR`** from the shared
   `.env`. Solution: `API_METRICS_ADDR` (:9464) and `WORKER_METRICS_ADDR`
   (:9465).
8. **Jaeger 2 has no `/api/traces`** (404). Solution: the e2e uses
   `/api/v3/traces` (OTLP JSON).
9. **The system page said 8.1 s per video minute; the traces said about
   21 s.** Old jobs (before M6) have no `started_at`: their video length was
   summed but not their time. Solution: sum both over the same jobs; a test
   case with a NULL `started_at`.
10. **"1 of 1 slot busy" for up to 10 s after a job finished.** Presence was
    only refreshed every 10 s. Solution: the runner signals `BusyChanged`
    and the worker refreshes at once. `TestBusyChangesAreSignalled`.
11. **Tests lost spans when run twice** (`-count=2`). A tracer stored in a
    package variable stays tied to the first provider installed. Solution:
    look the tracer up per span (`tracer()`).
12. **A negative queue wait in a test** (-146 s): a test row's `run_at`
    defaulted to its insert time. Solution: set times explicitly.
13. **Grafana stat titles were cut off** ("Job..."). Solution: two rows of
    three tiles and a shorter title.

## Verified results (run in this milestone)
- Go: `go test -race -count=1 ./...` all pass (new: 3 telemetry, 2 store,
  2 queue trace, 2 runner, 1 pipeline, 2 system, 2 HTTP, 2 config tests);
  the tracing tests also pass with `-count=2`; golangci-lint 0 issues.
- Web: 50 unit tests (5 new), lint, typecheck, production build clean.
- Browser e2e, 3 runs, 17/17 each
  (`bench/results/2026-12-10-m8-observability.md`; one generated 20 s 720p
  clip, one worker, local machine, every trace sampled):
  - whole trace 8.5 / 7.0 / 7.2 s; request 7-13 ms; queue wait 1.3 / 0.26 /
    0.22 s (the idle worker's 2 s ± 50% poll);
  - processing 6.7-7.2 s, of which **encode 5.7-6.1 s (85-88%)**,
    thumbnails 0.8-0.9 s, probe ~50 ms, upload (28 PutObjects) 29-49 ms,
    download 6-10 ms, publish 3-5 ms;
  - 68-80 spans per trace, 26-38 of them SQL;
  - system page counted each job within one refresh, and showed ~21 s per
    video minute (2.8x faster than real time), matching the traces.
- Machine: 4 vCPU Xeon 2.30 GHz, 15 GiB; Postgres 17.12, Redis 7.4.12,
  Prometheus 3.16.0, Jaeger 2.23.0, Grafana 13.3.3, FFmpeg 6.1.1.
- **Not measured yet**: the CPU/latency cost of tracing itself; anything
  under load or with several workers (M9); the CDN hit rate (M11).

## Key decisions and trade-offs
| Decision | Chosen | Alternative | Why |
|---|---|---|---|
| Carrying the trace through the queue | `traceparent` in the job row, same transaction | Separate table / Redis | One write, can't get out of step with the job |
| Queue wait | Measured by the database, back-dated span | Worker clock minus API clock | Clocks differ; one clock is always consistent |
| Incoming browser `traceparent` | Ignored as parent, kept as a link | Join the caller's trace | Anyone could choose our trace ids or force sampling |
| Trace backend locally | Jaeger 2 all-in-one | Grafana Tempo, an OTel Collector | One container with a UI; OTLP means the code doesn't care |
| Sampling | Keep everything (env-configurable) | 10% from day one | Tiny traffic; every upload's trace is useful. Revisit under load |
| `/metrics` | Own port (:9464/:9465) | On the public API port | Private by default |
| Labels | Route pattern, kind, outcome, step | Raw path, video id | Bounded cardinality |
| Queue gauges | Read from Postgres at scrape | Counted in memory | Right after restarts and across instances |
| Live workers | Presence table, 30 s window | Count workers from running jobs | Idle workers hold no job |
| System page data | Postgres, cached 5 s, aggregates only | Read Prometheus from the browser | No Prometheus on the internet; works without it |
| CDN hit rate | `null` + note | Estimate it | No CDN yet; an invented number is worse than none |

## How to run it
```bash
docker compose -f deploy/docker-compose.yml --env-file .env --profile observability up -d
set -a; . ./.env; set +a
go run ./api migrate
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 go run ./api
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 go run ./worker
cd web && npm run build && npm start
```
Upload a video, then: `/system` (http://localhost:3000/system), Grafana
http://localhost:3001, Jaeger http://localhost:16686 (service
`streamforge-worker`, operation `process transcode`), raw metrics
http://localhost:9464/metrics and :9465. E2E:
`node web/e2e/system-observability.mjs <clip.mp4> <api binary> [screens dir]`.

## 10 interview questions (with model answers)
1. **Your queue is a Postgres table. How does one trace span the API and
   the worker?**
   When the upload completes, the API starts an "enqueue transcode" span
   and writes its W3C `traceparent` into the job row, in the same
   transaction as the job. When the worker claims the job, it extracts that
   context and starts its spans as children. So the request, the wait in the
   queue, each pipeline step and every SQL and S3 call are one timeline.
2. **How do you show time spent waiting in the queue when no process was
   running then?**
   The claim statement returns `now() - run_at`, computed by Postgres, so no
   cross-machine clock comparison. The worker starts a "queue wait" span
   back-dated by that amount and ends it at the claim. It's an honest bar on
   the timeline built from a measured number.
3. **What did tracing actually tell you?**
   For a 20 s clip, encoding is 85-88% of the ~7 s of processing, thumbnails
   most of the rest, and storage plus SQL under 5%. Queue wait was the idle
   worker's poll interval, 0.2-1.3 s. So the first optimisation target is
   encoding, not the database or storage, and that is where M9 looks first.
4. **What is cardinality, and how did you control it?**
   Every distinct combination of label values is a separate time series. A
   label with a video id or a raw URL path creates a new series per video
   forever and can take Prometheus down. I label by chi's route pattern
   (`/api/videos/{videoID}`), job kind, outcome and pipeline step, all small
   fixed sets. A test checks two different video ids make one series.
5. **Counter, gauge, histogram: which did you use where?**
   Counters for things that only add up (requests, jobs by outcome, views
   counted); you query them with `rate()` or `increase()`. Gauges for
   current levels (queue depth, jobs in progress, active workers).
   Histograms for durations (requests, jobs, steps, queue wait) so I can ask
   for p50/p95 with `histogram_quantile`. For "processing time per minute of
   video" I used two counters and divide their increases, which is correct
   over any window, unlike averaging a ratio.
6. **Why read queue depth from Postgres on each scrape instead of counting
   in the app?**
   In-memory counts are wrong after a restart and different on each API
   instance. The database is the truth, and the query is cheap. Each
   instance reports the same numbers, so the dashboard uses `max()`, not
   `sum()`. If the read fails I emit only `queue_stats_up 0`; a fake zero
   would look like an empty queue.
7. **Why does the API ignore an incoming `traceparent`?**
   It's a public endpoint: anyone could send one, choosing our trace ids or
   forcing sampling. otelhttp's public-endpoint mode starts a new trace and
   keeps the caller's as a span link.
8. **How is the public system page protected from load?**
   It returns aggregates only, read through a 5 s server-side cache behind a
   mutex, so one set of queries per 5 s per instance however many people
   watch, plus `Cache-Control: public, max-age=5` so a CDN can absorb it. The
   page polls only while the tab is visible.
9. **How do you know how many workers are alive?**
   Each worker upserts a row every 10 s and whenever a job starts or ends;
   active means seen in the last 30 s. A clean shutdown deletes the row after
   its last job finishes; a crash just stops refreshing. Running jobs alone
   can't tell you, because idle workers hold no job.
10. **What does tracing cost, and how would you turn it down?**
    With no endpoint it's off: the no-op provider makes span calls nearly
    free. When on, spans are batched in memory and sent in the background;
    if the backend is down, spans are dropped, never waited on. I haven't
    measured the overhead yet. To reduce it I'd set
    `OTEL_TRACES_SAMPLER=parentbased_traceidratio` with a ratio; parent-based
    keeps a whole trace or none of it.

## 5 teach-back questions for you (answer in chat)
1. In Jaeger you see an upload's trace where "queue wait" is 45 s and
   "process transcode" is 7 s. What are two possible causes, and which
   system-page and Grafana numbers would tell them apart?
2. Explain why a "video id" label on the job-duration histogram is a bad
   idea, and what you would do instead if you needed one video's timing.
3. Walk through the life of the `traceparent` value from the browser
   finishing its upload to the "publish" span, naming each place it is
   written or read.
4. The system page says "Processing time per minute of video: 21 s". What
   exactly is measured, what is left out, and what bug made it say 8.1 s at
   first?
5. Prometheus shows `streamforge_queue_stats_up 0` for the API. What does
   that mean, what still works, and why not just report a queue depth of 0?
