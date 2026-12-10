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

## M2 changes
New settings, all from environment variables:
- **Storage**: `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`
  (required: the loop over a `map[string]string` collects one error per
  missing variable, so you see all of them at once), `S3_PUBLIC_ENDPOINT`
  (defaults to `S3_ENDPOINT`), `S3_REGION` (defaults to `us-east-1`; MinIO
  ignores it, R2 expects `auto` or accepts `us-east-1`).
- **Limits**: `MAX_UPLOAD_BYTES` (1 GiB), `MAX_DURATION_SECONDS` (600),
  `QUOTA_MAX_VIDEOS` (10), `QUOTA_MAX_BYTES` (5 GiB), `MAX_ACTIVE_UPLOADS`
  (2), `UPLOAD_STALE_AFTER` (24h).
- `positiveInt` is a **closure** that parses a whole number > 0 and appends
  to the shared `errs` slice on failure, so each line stays short and every
  bad value is reported. Byte sizes are plain numbers (`1073741824`) rather
  than "1GB" strings: no unit-parsing code to get wrong.

## M5 changes

### `MEDIA_BASE_URL` (required)
Where browsers fetch `videos/...`: `http://localhost:8081` (the local edge)
in development, the CDN domain in production.
- Trailing slashes are trimmed, so `https://media.example.com/` and
  `https://media.example.com` both work and URLs never contain `//`.
- It must parse as an **absolute http(s) URL with a host**. A relative
  value like `/media` would produce URLs on the web app's own host, which
  doesn't serve media: playback would fail only in the browser. Failing at
  start-up instead is the same "fail fast on bad config" rule as the other
  settings.
- Required, with no default: a wrong default (say localhost) in production
  would break playback for everyone silently.

## M7 changes
- `VIEW_FLUSH_INTERVAL` (default `10s`, at least `1s`): how often counts
  move from Redis to Postgres. Shorter = fresher dashboards, more writes;
  longer = fewer writes, more counts at risk in a crash (ADR 0027).

## M8 changes
- `MetricsAddr` from `API_METRICS_ADDR` (default `:9464`, `off` = "").
