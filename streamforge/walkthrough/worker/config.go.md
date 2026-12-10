# `worker/config.go`

Same pattern as `api/config.go`: read every setting once at startup, collect
**all** problems, report them together with `errors.Join`.

- `needStorage`: `worker dead`/`replay` work with only `DATABASE_URL`.
- `WorkerID` defaults to `hostname-pid`: unique per running process and
  readable in `jobs.locked_by` ("which worker had this job?").
- `positive` and `duration` are closures that parse and append to `errs`.
- `MaxDuration` (`MAX_DURATION_SECONDS`, 600) is the same limit the API checks
  against the browser's claim; here it is checked against the real file.
- `MaxHeight` (`MAX_SOURCE_HEIGHT`, 2160 = 4K).
- **`JOB_LEASE` must be at least 10 s.** Heartbeats run every lease/4; with a
  2 s lease a heartbeat every 0.5 s and any half-second database hiccup would
  make healthy workers lose their jobs. A validation rule encoding an
  operational lesson.

## M4 changes
`ENCODE_TIMEOUT` (default `30m`, must be a positive duration) →
`EncodeTimeout`, passed to the transcode handler. Why 30 minutes: sources are
capped at 10 minutes (`MAX_DURATION_SECONDS`), and the measured whole-job
time for a 60 s 1080p clip was 46.5 s on a 4 vCPU dev machine, so a
10-minute 1080p video should take well under 10 minutes there; 30 leaves room
for a slow shared VM. Going over is a permanent failure (see
`transcode.go.md`).

## M8 changes
- `MetricsAddr` from `WORKER_METRICS_ADDR` (default `:9465`, `off` = no
  metrics server) via `metricsAddr`.
  - Separate from the API's `API_METRICS_ADDR` because both read the same
    `.env`; one shared `METRICS_ADDR` made the second process fail to bind
    the port (an M8 bug).
