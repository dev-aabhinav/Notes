# `server/src/lib/logger.ts`: structured logging

**Hostel analogy.** Instead of scribbled diary notes, the office fills a form for every event:
time, desk, student id, what happened. Forms can be sorted and searched; scribbles can't.

- **pino** writes one JSON object per line: `{"level":30,"time":...,"req":{...},"msg":"..."}`.
  Hosting platforms and log tools can filter by field (e.g. all requests with status 500).
- `level`: from `LOG_LEVEL`. Messages below it are dropped (`silent` in tests).
- **`redact`**: replaces `Authorization`, `Cookie` and `Set-Cookie` header values with `"[Redacted]"`.
  Logs are copied to more places and seen by more people than the database; a logged token is a
  stolen session. Verified in the M1 smoke test (headers appeared only as `[Redacted]`).
- `transport: pino-pretty` only in development, for coloured human-readable lines. In production
  raw JSON is faster and machine-readable. `pino-pretty` is a devDependency, so it is not even
  installed in the production image.
- `pino-http` (in `app.ts`) adds one log line per request and `req.log`, a child logger tagged with
  a request id, so all lines from one request can be grouped.
