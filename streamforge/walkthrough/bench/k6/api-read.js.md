# `bench/k6/api-read.js`

## What this file is for (plain English first)
The **lobby crowd**: people who are not watching a film but browsing the
posters (home feed), reading a film's card (watch data), looking at "you
might also like" (related) and the "most popular this week" board
(Trending). Customers walk in at a **fixed rate**, N per second, whether or
not the staff keep up, like real visitors who do not wait for each other.
If the staff fall behind, the queue grows and you see it.

```mermaid
pie title Request mix
  "feed (first page)" : 45
  "feed (later page)" : 10
  "watch data" : 25
  "related" : 10
  "Trending" : 10
```

## Concepts introduced here
- **Open vs closed model**: `constant-arrival-rate` starts RATE iterations
  per second on whichever virtual users are free. A closed model (each user
  waits for its answer) slows down with the server and hides overload.
- **VU (virtual user)**: a k6 worker. `preAllocatedVUs`/`maxVUs` bound how
  many may be busy at once; if all are busy, k6 **drops** the iteration and
  counts it in `dropped_iterations`, a sign the server fell behind.
- **Thresholds**: pass/fail rules; tagged sub-metrics
  (`http_req_duration{name:feed}`) are only printed if they have one, so
  each endpoint gets a threshold mainly to appear in the summary.
- **p95**: 95% of requests were faster than this.

## Block by block
- Header: the mix and how to run it, plus `ONLY=` to send one endpoint.
- `RATE`, `MIX` (where each endpoint starts in [0, 1)), `ONLY` (validated).
- `options`: one scenario, `constant-arrival-rate`, `DURATION` (default
  60 s); thresholds: failures under 1%, p95 under 200 ms, no dropped
  iterations, plus per-endpoint p95.
- `setup()`: walks 10 feed pages to collect video ids and cursors; fails if
  fewer than 100 videos (not seeded).
- default function: picks x (random, or fixed by `ONLY`), sends the matching
  GET with labelled headers and a `name` tag; checks for 200.

## Tests
It is the test. M9 ran it at 200 to 3,200 requests/s, before and after the
fix (bench/results/2026-12-19-m9-load-tests.md).

## What would break if removed
The API capacity numbers and the before/after comparison in BENCHMARKS.md;
`endpoint-cost.sh` uses it too.
