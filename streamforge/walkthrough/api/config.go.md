# `api/config.go`

## What this file is for
Reads and validates every environment variable the API uses, once, at
startup. A missing `DATABASE_URL` stops the process immediately with a clear
message instead of failing later on the first request.

| Variable | Default | Meaning |
|---|---|---|
| `API_PORT` | 8080 | listen port |
| `DATABASE_URL` | required | Postgres connection URL |
| `REDIS_URL` | required | Redis URL |
| `COOKIE_SECURE` | false | `true` in production (HTTPS-only cookie) |
| `SESSION_TTL` | 720h | login lifetime (Go duration syntax) |
| `TRUSTED_PROXY_HOPS` | 0 | proxies in front of the API (see `middleware.go.md`, clientIP) |

## Block by block
- `loadConfig(getenv func(string) string)`: takes the lookup function as a
  parameter. Production passes `os.Getenv`; tests pass a function reading a map.
  Tests then never modify the real process environment, and can run in parallel.
- `strconv.ParseBool` accepts `true/false/1/0/t/f`; `time.ParseDuration`
  accepts `720h`, `30m`, `90s`; `strconv.Atoi` parses integers.
- Each problem is appended to `errs`; `errors.Join(errs...)` (Go 1.20+) combines
  them into one error whose message lists all of them (nil if the list is
  empty). *Why:* fixing config one error per restart is miserable.
- `c.SessionTTL <= 0` is rejected explicitly: `ParseDuration("-1h")` succeeds,
  but a negative TTL would create already-expired sessions.

## Tests (`config_test.go`)
- `TestLoadConfigDefaults`: only the two required URLs set → all defaults.
- `TestLoadConfigReportsAllErrors`: five problems → one error mentioning all five.
- `TestLoadConfigOverrides`: every variable set → every field changes.
