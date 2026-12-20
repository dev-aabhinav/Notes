# `pkg/queue/postgres.go`

## What this file is for (plain English first)
The to-do board implemented as the `jobs` table. Every operation is **one
SQL statement**, and each one also updates the video's status in the same
statement, so the job and the video can never disagree.

## Concepts introduced here

### `FOR UPDATE SKIP LOCKED`
`FOR UPDATE` locks the selected rows. Normally a second transaction wanting
the same row **waits**. `SKIP LOCKED` says "if a row is locked, pretend it
isn't there and take the next one". So 10 workers polling at once each get a
**different** job, nobody waits, and nobody gets the same job. It is the
standard way to build a queue on a relational database.

Analogy: ten editors reach for the board at once; instead of queueing behind
whoever is touching the top card, each takes the first card nobody is holding.

### Leases (visibility timeout)
A claim is not forever: `locked_until = now() + lease`. If the worker dies,
the lease runs out and the job comes back. SQS calls this the "visibility
timeout". The worker renews it with heartbeats.

### Fencing token
The problem leases alone don't solve: worker A claims job 42, then **freezes**
(a long garbage-collection pause, a network partition, a laptop lid closed)
for longer than its lease. The job is reaped and worker B claims it. Then A
wakes up, unaware, and marks job 42 "done" while B is halfway through.

The fix: every claim increments `attempts`, and every write a worker makes
includes the attempt it was given:
```go
const fenced = `id = $1 AND status = 'running' AND attempts = $2 AND locked_by = $3`
```
A's attempt is 1, the job's is now 2 → A's UPDATE matches 0 rows →
`ErrLeaseLost`. B is untouched. The attempt number is the **fencing token**
(term from Martin Kleppmann's writing on distributed locks). `locked_by` is
checked too, but the attempt alone suffices: `TestFencingSameWorkerName`
covers a restarted worker that reuses its name.

### Data-modifying CTEs
```sql
WITH claimed AS (UPDATE jobs ... RETURNING ...),
     video   AS (UPDATE videos ... WHERE id = (SELECT video_id FROM claimed))
SELECT ... FROM claimed
```
**CTE** = Common Table Expression, the `WITH name AS (...)` syntax. In
Postgres the parts can be `UPDATE`s, and **all of them run**, even the
`video` part that nothing selects from. One statement = one atomic change:
no window where the job is running but the video still says queued.

### `make_interval(secs => $2)`
Builds an SQL interval from a number of seconds (Go passes
`lease.Seconds()`, a float). Avoids formatting interval strings.

## Method by method

### `Claim`
Inner `SELECT ... WHERE status='pending' AND run_at <= now() ORDER BY run_at,
id FOR UPDATE SKIP LOCKED LIMIT 1` picks the oldest **due** job (`run_at` in
the future = still in backoff). The outer `UPDATE` makes it running,
increments attempts, sets the lease and worker. The `video` CTE moves a
`queued` video to `processing`. `pgx.ErrNoRows` → `(nil, nil)`: "nothing to
do" is not an error. `video_id` is nullable (jobs need not be about a video),
so it is scanned into a `*string`.

The partial index `jobs_pending_run_at_idx ON jobs (run_at) WHERE status =
'pending'` from M1 makes this fast however many finished jobs pile up.

### `Heartbeat`
Extends the lease; `progress = COALESCE($5, progress)` keeps the old progress
when none is sent. `nullJSON` turns a nil `RawMessage` into SQL `NULL`
rather than the JSON text `null` (which would overwrite progress with `null`).

### `Complete`
`succeeded`, `finished_at`, fenced.

### `Fail`
One `UPDATE` with `CASE`:
- dead if `$4` (permanent) **or** `attempts >= max_attempts`;
- otherwise pending with `run_at = now() + backoff`.
The video CTE sets `failed` (dead) or `queued` (retrying), only if the video
is `processing`. `RETURNING status` tells Go which happened. 0 rows →
`ErrLeaseLost`. The error text goes through `truncate`.

### `Release`
Back to pending, **`attempts = attempts - 1`**: shutting down is not the
job's fault, so it doesn't get a black mark. Video back to `queued`.

### `Reap`
```sql
UPDATE jobs SET status = CASE WHEN attempts >= max_attempts THEN 'dead' ELSE 'pending' END, ...
WHERE status = 'running' AND locked_until < now()
```
Expired leases are a crashed (or frozen) worker. The attempt **counts**: a
job that crashes its worker every time (a "poison pill", e.g. a file that
makes FFmpeg use all the memory) must end in dead-letter, not loop forever,
taking a worker down each round. Several workers reaping at the same moment
is safe: each `UPDATE` locks its rows and re-checks the `WHERE`, so a job is
reaped once. Uses the M1 partial index on running jobs' `locked_until`.

### `ListDead` / `Replay`
Operator tools. Replay resets `attempts` to 0 (a fresh set of 5) and moves
a `failed` video back to `queued`. Only `dead` jobs can be replayed.

### `truncate`
Error messages are cut to 2,000 bytes and cleaned with
`strings.ToValidUTF8`. Postgres rejects invalid UTF-8 in `text` columns, and
error text can contain anything (tool output from a corrupt file, or a cut in
the middle of a multi-byte character). Without this, **recording the failure
would itself fail**, and the job would be stuck running until its lease
expired. Two tests cover it.

## What would break if removed
- `SKIP LOCKED`: workers would queue up behind each other's locks; worse, with
  `LIMIT 1` a waiting worker can come back with no row at all.
- The fencing columns in `WHERE`: a frozen worker could mark someone else's
  job done.
- Counting reaped attempts: poison jobs loop forever.
- The video CTEs: job and video status drift apart after a crash.

## M6 changes
- **Claim** now also sets `started_at = now()` and `progress = '{}'`. Each
  claim starts a fresh attempt, so the studio never shows a timeline mixing
  attempt 1's steps with attempt 2's, and the queue wait is measured on the
  database clock (migration 00004).
- **Fail** sets `videos.failure_reason` when (and only when) the job goes
  dead: `CASE WHEN failed.status = 'dead' THEN $7 END` with
  `$7 = FailureReason(cause)`. A retryable failure leaves it NULL.
- **Reap** sets the "stopped responding" reason when a crashed job goes
  dead. **Replay** clears `failure_reason` along with re-queueing.
- New `FailureReason(cause)` and two constants. The rule: **permanent
  errors** keep their own message (they are written for people, e.g. "video
  is 12m0s long; the limit is 10m0s"), truncated to 500 characters;
  anything else gets a generic sentence. Retryable errors are our problem
  (storage blips, FFmpeg crashes) and their raw text can contain temp
  paths and tool output, so it stays in `jobs.last_error` for operators.

Film-studio picture: the editors' own notes on the to-do card stay in the
editing room; the director gets a polite note written for them.

## M8 changes
- **Claim returns the trace context and the wait.** `RETURNING ...,
  trace_context, GREATEST(EXTRACT(EPOCH FROM now() - run_at), 0)::float8
  AS waited`.
  - `now() - run_at` inside the same statement: **one clock** (the
    database's). The worker's clock may be seconds off from the API's;
    subtracting times from two machines would give nonsense (even negative
    waits).
  - `GREATEST(..., 0)` guards against a job claimed in the same instant it
    became due.
- **Replay clears `trace_context`** to `{}`: replaying a dead job days later
  starts a new trace instead of stretching an old one over days.

## M9 changes
No code change. The claim's `ORDER BY run_at, id` is now served exactly by
the index `jobs_pending_run_at_id_idx (run_at, id) WHERE status = 'pending'`
(migration 00008), so a claim reads one row even when many jobs share a
`run_at`. Measured: 2.65 ms per claim with 10,000 tied jobs before, 0.075 ms
after; queue overhead with 16 workers 1,390 to 3,574 jobs/s.
