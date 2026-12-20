# `worker/internal/runner/runner_test.go`

## Setup
Real Postgres queue; tiny intervals (heartbeat 50 ms, poll 20 ms, reap 50 ms)
so tests take milliseconds; `RetryBase` of 1 h so a failed job waits instead
of running again mid-test. `start(r)` runs the runner in a goroutine and
returns a `stop` that cancels and **waits until `Run` returns**, which is what
the shutdown tests need. `waitFor` polls a condition every 20 ms with a
timeout instead of sleeping a fixed time: fast when things are fast, and
still deterministic.

## Tests
| Test | Proves |
|---|---|
| `TestRunsJobAndSavesProgress` | job succeeds once; reported progress reaches the table via heartbeat |
| `TestFailureSchedulesRetry` | an error → pending, attempt 1, last_error set |
| `TestPermanentFailureAndUnknownKind` | both dead; the unknown kind's error names it |
| `TestPanicDoesNotKillTheWorker` | panic → failed attempt with "panicked" in the error; the next job still succeeds |
| `TestShutdownLetsRunningJobFinish` | SIGTERM during a 300 ms job with 5 s grace → job succeeded |
| `TestShutdownHandsJobBackAfterGrace` | a handler that only stops when cancelled; grace 100 ms → shutdown under 2 s, job pending, attempts 0 |
| `TestLeaseLostStopsTheHandler` | another worker's name written into the lock → handler cancelled within one heartbeat; the job (now "someone else's") untouched |
| `TestKilledWorkerJobIsRecovered` | see below |

## The kill -9 test, step by step
**Go concept: the helper-process pattern.** A test cannot `kill -9` part of
itself, so it re-runs its own test binary (`os.Args[0]`) as a child with
`-test.run=^TestHelperProcess$` and an environment variable. In the child,
`TestHelperProcess` sees the variable and becomes a worker; in a normal run it
skips. (The Go standard library tests `os/exec` this way.)

1. The child worker (lease 2 s) claims the job and prints `CLAIMED <id>`,
   then hangs forever while heartbeating.
2. The parent checks the job is `running`, locked by `doomed-worker`, attempt 1.
3. `cmd.Process.Kill()` sends **SIGKILL**: no cleanup code runs in the child,
   no release, exactly like an out-of-memory kill or a lost machine.
4. A healthy in-process runner (`rescue-worker`) reaps and finishes the job.
5. Assertions: the job succeeded; it took **at least 1.5 s** after the kill
   (recovery cannot happen before the 2 s lease expires: if it did, leases
   would not be working); attempts = 2; the video is `processing` (M3
   handlers do not mark videos ready).

The `TestHelperProcess` line shows as SKIP in normal runs: that is it doing
nothing when not launched as the helper. It is the only expected skip.

## M6 changes
`TestProgressIsLiveAndFinalProgressIsKept`, with heartbeats set to once an
hour so only progress saves and the final save can write, and
`ProgressInterval` 20 ms:
- a "steps" handler reports `encode` and waits until that appears in
  `jobs.progress` (proves it is live), then reports `done` and returns at
  once; the succeeded job's progress must say `done` (proves the final
  save, since no tick had time to run);
- a "breaks" handler reports `probe` and fails permanently; the dead job's
  progress must still say `probe`, the step it failed in.

## M8 changes
- The queued-video helper takes a context (`queuedVideoCtx(t, st, reqCtx)`)
  so `observe_test.go` can enqueue inside a request span.

## M9 changes
`newEnv(t testing.TB)`: same reason as `storetest` (the benchmark in
`throughput_test.go` reuses the helpers).
