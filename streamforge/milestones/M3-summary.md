# M3 summary: job queue and workers

## What was built and why
In film-studio terms: the editing room now runs. Finished deliveries put a
card on the to-do board; editors (workers) take cards, initial them every 15
seconds, screen the footage, and move the card to "done", back on the board
with a note, or into the "problem films" drawer. If an editor collapses,
their card's time runs out and the supervisor puts it back. If an editor
dozes off and wakes up late, the board no longer accepts their initials.

```mermaid
flowchart LR
    U[Upload complete] -- same tx --> J[(jobs: pending)]
    J -- SKIP LOCKED claim --> W1[worker 1]
    J -- SKIP LOCKED claim --> W2[worker 2]
    W1 -- heartbeat every 15 s --> J
    W1 -- download --> S[(MinIO / R2)]
    W1 -- ffprobe --> F[FFmpeg]
    W1 -- done / retry / dead --> J
    R[reaper every 30 s] -- expired leases --> J
```

Built:
- **`pkg/queue`**: the queue interface and its Postgres implementation:
  claim with `SKIP LOCKED`, leases and heartbeats, **fencing by attempt
  number**, retries with exponential backoff and jitter, permanent errors,
  dead-lettering after 5 attempts, a reaper that counts crashes as attempts,
  release on shutdown, list/replay. The video's status changes in the same
  SQL statement as its job.
- **`worker/internal/runner`**: the loop: concurrency slots, jittered
  polling, heartbeat goroutine, lease-loss cancellation, panic recovery, and
  graceful shutdown (30 s grace, then hand the job back).
- **`worker/internal/probe`** + **`pipeline`**: the first real pipeline step:
  download the original, verify its size, ffprobe it (rotation-aware), reject
  non-videos and over-limit files permanently, record duration and height.
- **Worker binary**: `worker`, `worker dead`, `worker replay <id>`, with config
  validation.
- **Docs**: ADR 0023, RUNBOOK.md (new), ADR 0011 updated, ARCHITECTURE §4,
  §6, §9 rewritten as built, README status M3, CI installs FFmpeg.

## Problems hit and how they were solved
- **Progress could be lost**: the first heartbeat code cleared stored
  progress *before* sending it; a failed heartbeat dropped it. Now cleared
  only after success, and only if no newer report arrived.
- **Invalid UTF-8 would break failure recording**: Postgres rejects invalid
  UTF-8, and error text can contain anything (tool output, a byte-index cut).
  The queue now sanitises every message; two tests cover it.
- **Temp paths leaked into user-facing errors**: seen in the manual run
  (`/tmp/sf-job-.../source: Invalid data...`). Stripped, with a test.
- **"job not found" for replaying a non-dead job** was misleading; reworded.
- **A test gap**: fencing was only tested with a different worker name;
  added the same-name case, where the attempt number alone must protect.
- **Docker wasn't running** in the fresh container; restarted dockerd and Compose.

## Verified results (run in this milestone)
- `go test -race -count=1 ./...`: every package passes; the only skip is
  `TestHelperProcess`, which is the kill test's child process doing nothing
  in a normal run. golangci-lint 0 issues; gofmt clean.
- Timing-sensitive runner tests ran 5 times in a row, all passing.
- `TestConcurrentWorkersNeverShareAJob`: 10 workers, 200 jobs, each processed once.
- `TestKilledWorkerJobIsRecovered`: a real worker process killed with SIGKILL;
  its job was recovered by another worker after the 2 s lease, attempt 2.
- Manual run with real binaries (`bench/results/2026-12-10-m3-worker-run.md`):
  a generated 60 s 720p clip probed as 60,000 ms / 720 px; 3 MB of random
  bytes dead-lettered after 1 attempt with the video `failed`; `dead`/`replay`
  worked; SIGTERM exit 0.
- CI green; the CI log shows FFmpeg 8.0.1 installed and the probe/pipeline
  packages taking 2-5 s (they ran, not skipped). Locally FFmpeg is 6.1.1.

Not measured yet: queue throughput, claim latency under load (M9).

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Lease + heartbeat (not a long transaction) | Recovery waits up to lease + reap interval (~90 s); no long-open transactions |
| Attempt number as fencing token | Every write carries two extra columns in its WHERE; zombie workers can't corrupt jobs |
| Crashes count as attempts | A job killed by deploys could die early in theory; graceful shutdown releases instead, so only real crashes count |
| Video status updated in the job's SQL | Atomic, but the Postgres queue now knows about videos |
| Permanent vs retryable errors | Handlers must classify; bad files fail fast instead of after ~10 minutes of retries |
| Polling (2 s ± 50%), no LISTEN/NOTIFY | Up to ~3 s pickup delay; fewer moving parts |
| Concurrency 1 per worker | Scale by running more workers; FFmpeg uses all cores anyway |
| M3 leaves valid videos in `processing` | Accurate (not processed yet); M4 finishes the job |

## How to run it
```bash
cd streamforge
make up && make migrate
make test                         # needs ffmpeg installed for worker tests
make api                          # terminal 1
make worker                       # terminal 2 (needs ffprobe)
cd web && npm run dev             # terminal 3; upload at http://localhost:3000/studio
go run ./worker dead              # dead-lettered jobs
go run ./worker replay <job id>
# see a job's state:
docker compose -f deploy/docker-compose.yml exec postgres \
  psql -U streamforge -c "select id, status, attempts, locked_by, progress, last_error from jobs order by id desc limit 5"
```

## 10 interview questions (with model answers)

**1. Why a Postgres queue instead of Kafka, RabbitMQ or SQS?**
Enqueueing has to be atomic with marking the video uploaded. With the queue
in the same database that's one transaction; with an external broker I'd need
an outbox table and a relay anyway. Load is a few jobs per minute, far below
what Postgres handles. It's behind an interface if that changes.

**2. How do multiple workers avoid taking the same job?**
The claim is one `UPDATE ... WHERE id = (SELECT ... FOR UPDATE SKIP LOCKED
LIMIT 1)`. The row lock means only one transaction can claim a row; SKIP
LOCKED makes others skip it and take the next one instead of waiting. A test
runs 10 workers over 200 jobs and checks each job is seen once.

**3. A worker crashes mid-job. What happens?**
It stops heartbeating, so its lease (`locked_until`) passes. Every worker runs
a reaper every 30 s that moves expired running jobs back to pending, and
another worker claims it with attempt 2. Outputs go to deterministic keys, so
re-running is safe. I test this by SIGKILLing a real worker process.

**4. What if the worker didn't crash, just froze for two minutes, and then
tries to mark the job done?**
That's the zombie case leases alone don't solve. Every write on a claimed job
includes the attempt number it was given (a fencing token). The new claim
incremented it, so the zombie's UPDATE matches zero rows and it gets
ErrLeaseLost. Its heartbeat fails the same way, and the runner cancels its
handler.

**5. Is processing exactly-once?**
No, at-least-once. A worker can do the work and crash before marking it
done. I make handlers idempotent instead: deterministic output keys, final
state written in one transaction, so a second run produces the same result.
Fencing prevents two workers from both *reporting*, but a zombie could still
redo work, which is harmless because of idempotency.

**6. How do retries work?**
Exponential backoff from 10 s, doubling, capped at 10 minutes, with equal
jitter so failed jobs don't all retry at the same moment. After 5 attempts
the job goes to dead-letter. Errors that retrying can't fix, like "this file
isn't a video", are marked permanent and dead-lettered immediately.

**7. What's a poison job and how do you handle it?**
A job that fails or crashes its worker every time, for example a file that
makes FFmpeg run out of memory. Lease expiries count as attempts, so after 5
crashes the reaper dead-letters it instead of letting it take down workers
forever. An operator inspects it with `worker dead` and replays after a fix.

**8. What happens during a deploy?**
The platform sends SIGTERM. The worker stops claiming, lets the running job
finish for up to 30 seconds, then cancels it and releases it back to the
queue without counting the attempt, since it wasn't the job's fault. If the
platform force-kills it anyway, the lease mechanism recovers the job.

**9. How do you keep the video's status consistent with its job?**
Each queue operation updates the video in the same SQL statement using
data-modifying CTEs: claim sets processing, retry or release sets queued,
dead sets failed. There's no moment where the job is dead but the video still
says processing. The trade-off is that the Postgres queue knows about videos.

**10. Why does the worker run ffprobe if the API already validated the upload?**
The API only saw what the browser declared; anyone can lie to an API. The
worker checks the real bytes: is there a video stream, how long is it, how
big is the picture, is it rotated. Portrait phone videos are stored landscape
with rotation metadata, so I use the displayed height, which decides the
renditions in M4.

## 5 teach-back questions for you (answer in chat)
1. Explain `FOR UPDATE SKIP LOCKED` in your own words. What would happen
   with ten workers if we used plain `FOR UPDATE` instead?
2. Worker A claims job 7 (attempt 1) and then freezes for 3 minutes; the lease
   is 60 seconds. Walk through, step by step, what happens to job 7 and what
   happens when A wakes up and calls Complete.
3. Why do lease expiries count as attempts, but graceful shutdowns don't?
4. Give one error the transcode handler treats as permanent and one it treats
   as retryable, and explain why each is classified that way.
5. What does "at-least-once delivery" mean, and what must every handler do
   because of it?
