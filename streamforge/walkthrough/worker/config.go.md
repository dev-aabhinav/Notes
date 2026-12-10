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
