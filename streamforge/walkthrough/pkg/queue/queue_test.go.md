# `pkg/queue/queue_test.go`

## What this file is for
Proves the queue's guarantees against a real Postgres (fresh database per test).

## Helpers
- `queuedVideo`: runs a real upload through `CreateUpload` + `CompleteUpload`,
  so the job is enqueued exactly as in production.
- `job(id)`: reads a job row directly, including `run_at > now()` ("is it
  in backoff?").
- `expireLease(id)`: sets `locked_until` into the past: **simulates time
  passing** without sleeping, so the tests stay fast and deterministic.

## Tests
| Test | Proves |
|---|---|
| `TestClaimHeartbeatComplete` | empty queue → nil; claim → video processing; leased job invisible to others; heartbeat saves progress, nil keeps it; complete; completing twice → ErrLeaseLost |
| `TestFencing` | after expiry + reap + reclaim, the stale worker's heartbeat/complete/fail/release are all refused; an impostor name is refused; the real owner succeeds |
| `TestFencingSameWorkerName` | a restarted worker with the same name is still fenced off by the attempt number |
| `TestRetriesThenDeadLetter` | failure with 1 h backoff → pending, in the future, not claimable, video queued; then 4 more failures → dead, video failed, never claimed again |
| `TestPermanentFailureSkipsRetries` | permanent → dead after 1 attempt, last_error kept |
| `TestReapDeadLettersPoisonJobs` | 5 expired leases → requeued 4 times, then dead; video failed |
| `TestReleaseDoesNotCountTheAttempt` | release → attempts back to 0, due now, video queued |
| `TestListDeadAndReplay` | list shows id, video, error; replay → video queued, claimable as attempt 1; replaying a non-dead or unknown job → ErrNotFound |
| `TestConcurrentWorkersNeverShareAJob` | 10 goroutines drain 200 jobs; no job seen twice; all succeeded |
| `TestBackoff` | 10 s, 20 s, 40 s, cap at 10 min; low random = half, high = almost full |
| `TestPermanent` | detection through wrapping; message unchanged |
| `TestLongErrorIsTruncatedToValidUTF8` | a 2,000-byte cut inside "é" stores 1,999 valid bytes |
| `TestInvalidUTF8ErrorIsStillRecorded` | raw `\xff\xfe` bytes are dropped instead of failing the update |

## An honest limit of the concurrency test
It proves no job is handed out twice. It does not prove `SKIP LOCKED` is
**necessary**: with plain `FOR UPDATE`, workers would wait on each other and
some would come back empty-handed early, but there would still be no
duplicates. What `SKIP LOCKED` buys is throughput (no waiting), which is a
performance property; M9's load tests are where that gets measured.

## M6 changes
- Helper `failureReason(t, videoID)` reads `videos.failure_reason`.
- `TestRetriesExhaustedHideTheRawError`: five retryable failures with the
  message "s3: connection reset by 10.0.0.7" (backoff skipped by setting
  `run_at = now()`). No reason while retries remain; once dead the reason
  mentions an operator and does **not** contain the internal IP.
- `TestClaimStartsAFreshAttempt`: an attempt saves progress and is
  released; `started_at` is moved an hour back; the next claim must leave
  progress `{}` and `started_at` within the last minute.
- The permanent-failure test now checks the reason is the error's own
  message; the reap test checks the "stopped responding" reason; the
  replay test checks the reason is cleared.

## M8 changes
- The `queuedVideo` helper now calls `queuedVideoCtx(t, e, reqCtx, n)`, so
  `trace_test.go` can complete an upload inside a span. Old tests are
  unchanged (they pass `context.Background()`).

## M9 changes
New `TestClaimWithTiedBacklog`: 500 jobs inserted in one statement (same
`run_at`). The claim must return the smallest id, and with seq scans
switched off for one transaction (`SET LOCAL enable_seqscan = off`; on a
tiny test table a full scan is genuinely cheaper) the claim's `EXPLAIN` must
use `jobs_pending_run_at_id_idx` and contain no `Sort`. It failed before
migration 00008 (the plan showed an Incremental Sort) and passes after. A
**plan test** like this guards performance, which ordinary tests cannot see.
