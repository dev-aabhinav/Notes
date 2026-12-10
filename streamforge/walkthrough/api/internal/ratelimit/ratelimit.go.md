# `api/internal/ratelimit/ratelimit.go`

## What this file is for
Limits how often one client can do something (sign up, log in), to slow down
password guessing and sign-up spam. Counters live in **Redis**, so every API
instance shares them. Analogy: a bouncer with a clicker per visitor who resets
the clicker every minute.

## Algorithm: fixed window
Per (action, client) there is one Redis counter that expires at the end of the
window:
```
attempt 1: INCR rl:login:ip:1.2.3.4 -> 1   (and set TTL 60 s)
attempt 2: INCR ...                  -> 2
...
attempt 21: INCR ...                 -> 21  > 20  => refused
after 60 s the key expires; the next attempt starts again at 1
```
- **Trade-off:** around a window boundary a client can do up to 2x the limit
  in a short burst (20 at 0:59, 20 more at 1:00). A *sliding window* or *token
  bucket* is smoother but needs more state or a Lua script. For slowing
  guessing, 2x for a moment does not matter; one round trip per check does.

## Redis concepts (first appearance)
- **Redis:** an in-memory key-value server; single-threaded, so each command is
  atomic.
- `INCR key`: add 1 and return the new value (creates the key at 0 first).
- `EXPIRE key seconds NX`: set a time-to-live **only if the key has none**
  (`NX`, Redis 7+).
- `MULTI ... EXEC`: run several commands as one unit.
- **Pipeline:** send several commands in one network round trip.

## Block by block
```go
_, err := l.rdb.TxPipelined(ctx, func(p redis.Pipeliner) error {
	incr = p.Incr(ctx, k)
	p.ExpireNX(ctx, k, window)
	return nil
})
return incr.Val() <= limit, nil
```
- `TxPipelined` = pipeline wrapped in MULTI/EXEC: both commands go in one round
  trip and run back to back. *Why it matters:* with separate commands, a crash
  between INCR and EXPIRE would leave a counter with **no expiry**, locking that
  client out forever.
- `ExpireNX` instead of `Expire`: *what breaks with plain Expire:* every attempt
  would push the expiry 60 s into the future, so a client retrying every 10 s
  would never get out of the window.
- `incr` is filled in when the pipeline executes; `incr.Val()` reads the result.
- `prefix` (e.g. `"rl:"`) namespaces our keys in Redis; tests use a random
  prefix so parallel runs never share counters.

## Tests (`ratelimit_test.go`)
- `TestAllowUpToLimit`: 3 allowed, 4th refused, another key unaffected.
- `TestWindowExpires`: limit 1 per second; second attempt refused; after 1.1 s
  allowed again. This test sleeps because Redis expiry is real time; 1 s is
  Redis's smallest TTL unit with `EXPIRE`, so the sleep is as short as possible.
