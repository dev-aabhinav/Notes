# `api/internal/ratelimit/ratelimit_test.go`

- `newLimiter(t)`: connects to `TEST_REDIS_URL` (skips if unset) and uses the
  prefix `test:<random>:` so concurrent test runs never share counters.
  `t.Cleanup` closes the Redis client.
- `TestAllowUpToLimit`: attempts 1-3 allowed, attempt 4 refused; a different
  key has its own independent counter.
- `TestWindowExpires`: limit 1 per 1 s window; 2nd attempt refused; after
  sleeping 1.1 s the key has expired and the next attempt is allowed. It must
  really sleep, since expiry happens inside Redis on the real clock.
