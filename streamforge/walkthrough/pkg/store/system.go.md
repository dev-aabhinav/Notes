# `pkg/store/system.go`

## What this file is for (plain English first)
The SQL behind the **lobby board** (system page) and the manager's queue
gauges: how many films are waiting, how many editors are in, how many films
were finished each minute, and how long processing takes per minute of
film. Also the editors' sign-in (`WorkerSeen`) and sign-out (`WorkerGone`).

```mermaid
flowchart LR
    W[worker every 10 s<br/>and on busy change] -- WorkerSeen --> T[(workers)]
    W -- "clean exit: WorkerGone" --> T
    J[(jobs)] --> QS[QueueStats<br/>one row of counts]
    T --> QS
    J --> TP[Throughput<br/>60 minutes + 24 h sums]
    QS --> C[Prometheus collector]
    QS --> S[GET /api/system]
    TP --> S
```

## Concepts introduced here
- **Upsert with a side job**: `WITH gone AS (DELETE ... older than 1 day)
  INSERT ... ON CONFLICT (id) DO UPDATE`. One statement refreshes this
  worker and sweeps long-dead rows, so no separate cleanup job is needed.
- **One database clock**: every "how long" is `now() - something` inside
  Postgres. The API's and worker's clocks can disagree by seconds; the
  database's never disagrees with itself.
- **Scalar subqueries in one SELECT**: several counts in one round trip,
  each able to use its own index.
- **`generate_series` zero-fill per minute**: 60 minute rows LEFT JOINed to
  finished jobs, so quiet minutes show as 0, not missing.
- **`count(*) FILTER (WHERE ...)`**: several conditional counts in one
  pass.
- **Comparing like with like**: processing seconds and video seconds are
  summed over the **same** jobs. A real bug in M8: jobs from before M6 have
  no `started_at`; their video length was summed but their time was not,
  and the page said 8.1 s per video minute instead of about 21 s.
- **`tracer()` as a function, not a variable**: a tracer stored in a
  package variable stays tied to whichever provider existed when it was
  made, so tests installing their own provider (or running twice with
  `-count=2`) lost spans. Looking it up per span fixes that.

## Block by block
- `tracer()`: see above; used by `CompleteUpload` in `uploads.go`.
- `WorkerActiveWithin = 30 s`: two missed 10 s refreshes means gone.
- `WorkerSeen(id, version, slots, busy)`, `WorkerGone(id)`.
- `QueueStats` struct: `Due`, `Delayed` (retry backoff), `Running`,
  `Dead`, `OldestDue`, `WorkersActive`, `SlotsTotal`, `SlotsBusy`.
- `QueueStats()`: one statement; the job counts are subqueries, the worker
  counts come from the outer `FROM workers WHERE last_seen_at > now() -
  30 s`.
- `JobMinute`, `Throughput` structs.
- `Throughput()`:
  1. The per-minute query: `generate_series(date_trunc('minute', now()) -
     59 min, date_trunc('minute', now()), 1 min)` LEFT JOIN jobs on the
     minute; succeeded and dead counted with FILTER. The last row is the
     current minute so far. Times converted to UTC.
  2. The 24 h query over transcode jobs: succeeded and dead counts; video
     seconds and processing seconds over succeeded jobs with both a start
     time and a length; and a subquery for the average queue wait
     (`started_at - run_at`) of jobs claimed in the last hour that are not
     back in `pending` (their `run_at` already points at the next try).

## Tests
`system_test.go`: `TestSystemStats`.

## What would break if removed
No system page, no queue gauges, and workers could not report presence.
