# `worker/main.go` (rewritten in M3)

The M0 version only waited for SIGTERM. Now it is a real worker with three
subcommands:
```
worker              run: process jobs until SIGTERM (default)
worker dead         list dead-lettered jobs
worker replay <id>  requeue a dead job
```

## Structure (same shape as `api/main.go`)
- `main` → `run` returns an error instead of calling `os.Exit`, so deferred
  cleanups (closing the database pool) always run. `main` logs and exits 1.
- `loadConfig(os.Getenv, cmd == "run")`: storage settings are only required
  for `run`; the operator commands only touch the database.
- `signal.NotifyContext(..., os.Interrupt, syscall.SIGTERM)`: a context
  cancelled on Ctrl+C or SIGTERM (what Docker and Fly send before stopping a
  machine). The runner watches it.
- `store.Open` + `queue.NewPostgres(st.Pool())`: the queue shares the store's
  connection pool.

## `work`
1. Build the storage client and `Ping` it: fail at startup, not on the first job.
2. Build the transcode handler with the limits from config.
3. Build the `Runner`: handlers map `"transcode" → transcode.Handle`.
   **Go concept: method values.** `transcode.Handle` (no parentheses) is a
   function value bound to that `transcode` instance; it fits the `Handler`
   type because the signatures match.
4. `r.Run(ctx)` blocks until shutdown is complete (running jobs finished or
   handed back), then "worker stopped" and exit 0. The manual run recorded in
   `bench/results/2026-12-10-m3-worker-run.md` showed exactly that.

## `replay`
Parses the id with `strconv.ParseInt`; maps `queue.ErrNotFound` to "there is
no dead job with id N". The first wording, "job not found", was misleading
for a job that exists but is not dead; changed after trying it by hand.

## `listDead`
**Go concept: `text/tabwriter`** pads tab-separated cells into aligned
columns for a readable terminal table. `w.Flush()` writes it out (and
returns any write error).

## M4 changes
- `work` calls `st.CheckSchema(ctx)` first: the worker refuses to start
  against a database missing migrations (see `pkg/store/store.go.md`).
- The transcode handler gets `EncodeTimeout: cfg.EncodeTimeout`.

## M8 changes
- The logger is wrapped with `telemetry.WithTraceIDs`.
- `telemetry.SetupTracing(ctx, "streamforge-worker", ...)`, with a deferred
  shutdown (5 s) that sends the last buffered spans.
- A registry and `ServeMetrics` on `WORKER_METRICS_ADDR` (default :9465,
  "off" disables); pipeline and runner metrics registered on it.
- **Presence** (`announce`): writes this worker's row in `workers` at start,
  every `PresenceInterval` (10 s) and whenever `BusyChanged` fires; deletes
  it on a clean stop.
  - It runs on **its own context**, cancelled only after `r.Run` returns:
    during the shutdown grace period the worker is still finishing a job
    and must still be counted. (The first version used the main context and
    vanished from the page while still working.)
  - A failed refresh is only logged: the real work does not depend on
    being counted.
