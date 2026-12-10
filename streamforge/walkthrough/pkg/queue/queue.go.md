# `pkg/queue/queue.go`

## What this file is for (plain English first)
The editing room's to-do board, described as a Go **interface**: what any
job queue must be able to do, without saying how. `postgres.go` is the one
implementation today.

Film-studio picture:
- **Claim**: an editor takes the next card and writes "mine until 3:15" on it.
- **Heartbeat**: every few minutes they cross that out and write a later time.
- **Complete**: card to "done".
- **Fail**: card back on the board with a note ("try again after lunch"),
  or into the "problem films" drawer (dead-letter) if it keeps failing.
- **Release**: "I'm going home, someone else take this", without a black mark.
- **Reap**: the supervisor's round: any card whose time ran out goes back on
  the board (its editor must have collapsed).

## Concept: at-least-once delivery
The package comment says it plainly: a job can run **more than once**. A
worker can finish the work, then crash before marking it done; the job comes
back and runs again. "Exactly once" is impossible to guarantee across a crash,
so the honest design is: **at-least-once delivery + idempotent handlers**
(running twice = same result). Interviewers love this point.

## Types
- `Job`: what a worker holds. `Attempt` doubles as the **fencing token**
  (see `postgres.go.md`). `Progress` is `json.RawMessage`: **Go concept:**
  a `[]byte` holding raw JSON that `encoding/json` passes through untouched.
- `Outcome`: `Retrying` or `Dead`, returned by `Fail` so the caller can log
  which happened. **Go concept: typed string constants**: `type Outcome
  string` makes `Outcome` its own type, so a random string cannot be passed
  where an `Outcome` is expected.
- `ErrLeaseLost`: "you don't own this job any more: stop, report nothing".
- `ErrNotFound`: for replaying a job that is not dead.

## The `Queue` interface
Six methods. **Enqueue is missing on purpose**: jobs are created inside the
transaction that creates the work (`store.CompleteUpload`), so "video
queued" and "job exists" commit together. That atomicity is the main reason
the queue lives in Postgres (ADR 0011).

**Go concept: interfaces are satisfied implicitly.** `Postgres` never says
"implements Queue"; having the methods is enough. `postgres.go` adds
`var _ Queue = (*Postgres)(nil)` so the compiler checks it.

## Permanent errors
```go
type permanentError struct{ err error }
func (p permanentError) Unwrap() error { return p.err }
func Permanent(err error) error { return permanentError{err} }
func IsPermanent(err error) bool { var p permanentError; return errors.As(err, &p) }
```
A handler says "retrying cannot fix this" by wrapping its error:
`return queue.Permanent(errors.New("not a video"))`.
- `Unwrap` makes the wrapper transparent to `errors.Is`/`errors.As`, and the
  message is unchanged.
- `IsPermanent` uses `errors.As`, so it still works after more wrapping
  (`fmt.Errorf("probe: %w", queue.Permanent(...))`); `TestPermanent` checks it.
This is the **error wrapping** idiom: attach meaning to an error without
losing the original.

Why distinguish at all? Retrying "this file is random bytes" five times
wastes ~10 minutes of backoff and five downloads, and delays telling the user.
Retrying "storage timed out" is exactly right.

## `Backoff`
```
d = base, doubled (attempt-1) times, capped at max
return d/2 + random * d/2
```
- **Exponential**: 10 s, 20 s, 40 s ... 10 min. A struggling dependency gets
  more breathing room each time.
- **Equal jitter**: half fixed, half random. Compare with the browser
  uploader's *full* jitter (0 to d): here I want a guaranteed minimum wait,
  because an immediate retry of a server-side failure is rarely useful.
- The loop stops doubling once `d >= max`, so a huge attempt number cannot
  overflow the duration (time.Duration is an int64 of nanoseconds; doubling
  it 64 times would wrap around to a negative number).
- `random` is injected, so `TestBackoff` is deterministic.

## M8 changes
- `Job` gains two fields:
  - `TraceContext map[string]string`: the enqueuing span's trace context
    (`telemetry.Carrier` format; may be empty).
  - `Waited time.Duration`: how long the job was due before this claim,
    computed by the database.
