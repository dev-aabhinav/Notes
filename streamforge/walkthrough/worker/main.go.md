# `worker/main.go`

## What this file is for
The entry point of the processing worker, the **editor** in the film-studio
analogy. In M0 it starts, logs one line and waits to be stopped. Why ship an
idle binary? So that the build, CI, and later Docker images and deploy config
treat the worker as a real service from day one. In M3 it gains the job loop
(claim a card from the to-do board, work on it, mark it done); in M4, FFmpeg.

## Block by block

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()
logger.Info("worker started (no queue yet: arrives in M3)", "version", buildinfo.String())
<-ctx.Done()
logger.Info("worker stopped")
```
- Same JSON logger and same signal-to-context pattern as `api/main.go` (read
  that walkthrough first; every concept is explained there).
- `<-ctx.Done()` blocks until Ctrl-C or SIGTERM.
- **Why the context matters for a worker** (preview of M3): when a deploy sends
  SIGTERM, the worker must not start a new job, and must either finish the
  current encode or hand the job back. The job loop will check `ctx` between
  steps and pass it to FFmpeg via `exec.CommandContext`, so cancelling `ctx`
  kills the FFmpeg child process. If a worker is killed hard instead (SIGKILL,
  out of memory), the queue's visibility timeout makes another worker pick the
  job up (ARCHITECTURE.md, "what happens when a worker crashes").

## Tests
None yet: there is no logic to test. The binary is built by CI
(`go build ./...`) and was started and stopped by hand in M0.
