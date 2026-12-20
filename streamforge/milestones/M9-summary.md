# M9 summary: load tests, the first real bottleneck, and the fix

## What was built and why
In cinema terms: before opening night you hold **rehearsal screenings** in a
**separate rehearsal theatre** with **cardboard customers** wearing
"REHEARSAL" badges, and you time everything. M9 built that theatre, ran four
kinds of rehearsal, found the counter where the queue really forms, fixed
it, and ran the same rehearsals again.

Built:
1. **The rehearsal theatre** (`bench/loadtest.sh`): its own database
   `streamforge_loadtest` and Redis db 1, wiped on `up`, with its own API and
   worker. `migrate` swaps in new code on the same data for before/after.
2. **Cardboard catalogue** (`bench/cmd/loadseed`): 200 channels, 5,000 ready
   videos over 30 days, 7 days of views. Refuses any database not named
   "loadtest"; checks publish times are spread out.
3. **Badges** (`bench/k6/lib.js` + `observe.go`): User-Agent
   `streamforge-loadtest/k6`, header `X-Load-Test` (the API logs it as
   `load_test` and puts it on the trace span), client IPs from 198.18.0.0/15.
4. **Four workloads**: `api-read.js` (open model, a mix of feed, watch,
   related, Trending), `viewers.js` (players at playback speed),
   `uploads.js` (browser-style multipart uploads, then queue drain), and the
   Go benchmark `BenchmarkQueueThroughput`.
5. **Measuring cost, not only latency**: `bench/endpoint-cost.sh` (CPU ms per
   request for one endpoint), `bench/sql/*.sql` (`EXPLAIN ANALYZE` scripts).
6. **The fixes**: Trending cached 30 s in each API process (with a stampede
   guard); related videos as two index scans; migration 00008 so the job
   claim stays one-row with a tied backlog. Tests for each.
7. **Docs**: `docs/BENCHMARKS.md` (method, workloads, tables, chart,
   analysis, what is not measured), results file with raw logs, ADRs 0029
   (method) and 0030 (fixes), runbook sections, the chart drawn from raw data.

```mermaid
flowchart LR
  S[sweep api-read<br/>200..1,600 req/s] --> K[knee at ~1,000-1,200/s,<br/>all endpoints slow together]
  K --> C[endpoint-cost.sh:<br/>Trending 11.19 ms DB CPU/request,<br/>67% of DB work for 10% of traffic]
  C --> E[EXPLAIN: sums 35k rows,<br/>same answer for everyone]
  E --> F[cache 30 s + stampede guard;<br/>related as 2 index scans]
  F --> A[same sweep: p95 under 200 ms<br/>up to 2,400/s]
  A --> N[next limit: 4-connection pool<br/>diagnosed, left for M11]
```

## Problems hit and how they were solved
1. **The seeder bug and a wrong first "bottleneck".** The first seed put
   `random()` in a `LATERAL` subquery that did not mention the outer row;
   Postgres ran it once, and 5,000 of 5,002 videos got the same publish
   time. On that data the home feed read all 5,000 rows per page (the index
   on `published_at` could not break ties by id), so the feed looked like
   the bottleneck, and I wrote and measured an index for it. A later feed
   page being *slower* than the first one did not fit; checking the data
   showed 3 distinct publish times. Fixed the seeder, added a check that
   fails on such data, re-ran everything, dropped the feed index (no
   benefit on real-looking data), kept the discarded runs in a clearly
   labelled raw file. Lesson: check the data's shape before trusting a plan.
2. **Unsaved numbers.** The first per-endpoint CPU numbers were printed, not
   saved, and reusing run ids overwrote their k6 logs. Under the honesty
   rule they could not be quoted, so I wrote `endpoint-cost.sh`, which saves
   its output, and measured again with both binaries.
3. **`head -3` killed `tee`.** Piping the cost script into `head` sent
   SIGPIPE to `tee`, so the saved files lost their last lines. The k6 logs
   were complete, so the numbers were read from them.
4. **A second tie problem, in the queue.** The benchmark enqueues its jobs
   in one statement, so they share `run_at`; the claim orders by
   `(run_at, id)` but the index held only `run_at`, so each claim sorted the
   whole backlog. This one is real (a backfill does exactly this), so it got
   migration 00008 and a plan test.
5. **The "before" binary had no `load_test` log field** (it predates M9).
   Its 369,619 request lines are labelled only by their 198.18.x.x address;
   documented in the results.
6. **Docker stopped mid-session**; restarted the daemon and the Compose
   stack, then re-ran the full test suite.
7. **`/api/system` is cached 5 s**, so queue drain times are ±5 s; said so.
8. k6 could not be fetched from GitHub (out of scope), so the official
   Docker image `grafana/k6:1.8.3` is used with `--network host`.

## Verified results (run in this milestone)
All load-test traffic; one 4 vCPU machine running Postgres, Redis, MinIO,
the edge, API, worker and k6 together. Raw output in
`bench/results/raw-2026-12-19-m9-*.log`.

| What | Before | After |
|---|---|---|
| API mix, p95 at 1,200 req/s | 670.74 ms | 1.86 ms |
| Highest rate tested with p95 under 200 ms | 1,000/s | 2,400/s |
| Trending, database CPU per request | 11.19 ms | 0.01 ms |
| Related, database CPU per request | 2.23 ms | 0.76 ms |
| Mix, database CPU per request (weighted) | ~1.67 ms | ~0.40 ms |
| 2,800 req/s with 4 vs 8 DB connections (diagnosis) | p95 901.91 ms, 730 dropped | p95 43.1 ms, 0 dropped |
| Claim with 10,000 tied jobs (`EXPLAIN ANALYZE`) | 2.65 ms, 10,000 rows | 0.075 ms, 1 row |
| Queue overhead, 16 workers, median of 3 | 1,390 jobs/s | 3,574 jobs/s |

Viewers through the edge: 50, 200, 500 and 1,000 viewers, 0 late segments,
segment p95 under 1.4 ms, cache hits 95.73-100%; 1,000 viewers straight from
storage: segment p95 1.82 ms vs 0.87 ms via the edge. Uploads: 10/10, 20/20
and 20/20 succeeded; 20 videos took 155 s to process with one job slot,
115 s with two. Tests: `go test -race ./...` all pass, golangci-lint 0
issues. Not measured: anything over a real network, the deployment (does not
exist yet), more than 5,000 videos.

## Key decisions and trade-offs
| Decision | Why | Trade-off |
|---|---|---|
| Separate load-test database and Redis db | Fixture rows never touch real work | Needs Docker; not in CI |
| Three labels on every request | Load-test traffic can always be told apart | A little plumbing in the API log/span |
| Open model for API reads | Shows overload honestly (no coordinated omission) | Needs many VUs at high latency |
| Measure CPU per request per endpoint | Latency can't say which endpoint is expensive under load | Needs Postgres on the same machine (reads /proc) |
| Cache Trending 30 s per process, mutex during load | Same answer for all, inputs change every 10 s; one query per expiry | Up to 30 s staler; one query per instance per 30 s |
| Related as UNION ALL of two index scans | Stops after N rows instead of sorting every video | Longer SQL |
| Claim index `(run_at, id)`, drop `(run_at)` | Index order = ORDER BY; one-row claims on tied backlogs | Plain CREATE INDEX locks writes briefly |
| Drop the feed `(published_at, id)` index | Only helped on the broken seed | Ties on publish time (unlikely) would be slow |
| Leave the pool size for M11 | Right size depends on the production DB's connection limit | Local capacity stays ~2,400/s |

## How to run it
```bash
docker compose -f deploy/docker-compose.yml --env-file .env up -d
bench/loadtest.sh up
RUN_ID=r400 bench/loadtest.sh k6 api-read.js -e RATE=400 -e DURATION=60s
bench/endpoint-cost.sh mine trending 200
RUN_ID=u10 bench/loadtest.sh k6 uploads.js -e UPLOADERS=10
RUN_ID=v200 bench/loadtest.sh k6 viewers.js -e VIEWERS=200 -e HOLD=2m
bench/loadtest.sh down
go test ./worker/internal/runner -run '^$' -bench QueueThroughput -benchtime 10000x -count 3
python3 bench/charts/api_read_p95.py
```

## 10 interview questions (with model answers)
1. **How did you find the bottleneck?**
   I swept the API with a fixed arrival rate and found the knee between
   1,000 and 1,200 requests a second, with every endpoint slowing down
   together, which points to a shared resource, not one handler. Latency
   under load can't tell you which endpoint is expensive, so I ran each
   endpoint alone and measured CPU per request for Postgres and the API.
   Trending cost 11 ms of database CPU against 0.5 ms for the feed: 10% of
   the traffic, two thirds of the database's work. `EXPLAIN ANALYZE`
   showed why: it sums a week of daily views for every video on every call.
2. **Why a cache and not a faster query?**
   Trending is the same for every visitor, and its inputs only change when
   view counts are flushed every 10 s. Computing it per request is wasted
   work however fast the query gets. A 30 s cache turns thousands of
   queries a minute into two per API instance. A precomputed table would
   help more with many instances, but costs a job and a table; I'd switch
   when there are enough instances for it to matter.
3. **What is a cache stampede and how did you prevent it?**
   When a popular cached value expires under load, every request misses at
   the same moment and they all hit the database. I hold a mutex while
   loading, so the first request refreshes and the rest wait a few
   milliseconds for its answer. Errors aren't cached, so a failed refresh
   is retried by the next request. There's a test with 50 concurrent
   callers expecting exactly one load.
4. **Open versus closed load model: which did you use and why?**
   Open for API reads: k6 starts N requests a second regardless of
   responses, like independent visitors. A closed model, where each user
   waits for its answer, sends fewer requests exactly when the server is
   slow, so overload looks like a slower healthy server; that's coordinated
   omission. For viewers I used a closed model on purpose, because a player
   really does wait for each segment.
5. **How do you make sure load-test traffic is never mistaken for users?**
   Separate database and Redis, fixture rows named "[load test]", and every
   request labelled three ways: User-Agent, an X-Load-Test header that the
   API writes into its log line and trace span, and a client IP from
   198.18.0.0/15, the range reserved for benchmarking. And I never point a
   load test at the public deployment.
6. **Tell me about a mistake you made in this work.**
   My first seed gave every video the same publish time, because Postgres
   evaluated a random() in an uncorrelated subquery once. On that data the
   feed read every row per page and looked like the bottleneck; I even
   wrote an index for it. A later page being slower than the first didn't
   add up, so I checked the data, found three distinct timestamps, fixed
   the seeder, added a check that fails on such data, re-ran everything and
   dropped the index. Plans depend on data shape; check it first.
7. **Why did the related-videos query read every video?**
   It sorted by `channel_id = $2` first, a computed boolean no index holds,
   so Postgres had to read every ready video and sort to keep 12. I split
   it into two queries, same channel and everyone else, each walking an
   index newest-first and stopping at 12, joined with UNION ALL and a
   `part` column in ORDER BY, because UNION ALL doesn't promise order. From
   about 5,000 rows to 25.
8. **What was wrong with the job claim?**
   It orders by `(run_at, id)` but the index was on `run_at` alone. Jobs
   inserted in one transaction share `now()`, so with a backlog enqueued at
   once Postgres read every pending job and sorted them to pick one: 2.65 ms
   per claim at 10,000 jobs. With `(run_at, id)` in the index it reads one
   row. Queue overhead went from about 1,400 to 3,600 jobs a second with 16
   workers, and a test checks the plan has no Sort.
9. **What limits the API now?**
   At 2,400 requests a second the machine was still 40% idle. The API has
   four database connections, pgxpool's default, and requests queue for
   them; endpoints making two queries had twice the p95. With eight
   connections, 2,800 a second went from 900 ms p95 to 43 ms. I didn't
   change it, because the right pool size depends on the production
   database's connection limit, which I decide at deployment.
10. **How much do you trust these numbers?**
    As comparisons, a lot: same machine, same data, same scripts, raw output
    saved. As capacity figures, not much: everything including k6 shared
    four CPUs, there's no network, and the data is 5,000 fixture videos.
    The docs say what was not measured: real bandwidth, the deployment,
    bigger catalogues.

## 5 teach-back questions for you (answer in chat)
1. Explain to a non-engineer why measuring each endpoint's CPU per request
   found the problem when the latency numbers under load could not.
2. The Trending cache holds a mutex while it queries Postgres. Describe what
   happens, request by request, when the cached list expires while 500
   requests a second are arriving, and what would happen without the mutex.
3. Why did giving 5,000 videos the same publish time make the home feed
   slow, and why did the existing index work fine once the times were
   spread out?
4. Using Little's law, explain why k6 started dropping requests at 1,600 per
   second with the M8 code even though its limit was 6,400 virtual users.
5. The next bottleneck is the connection pool. What would you need to know
   about the production database before choosing a pool size, and what
   goes wrong if you set it too high?
