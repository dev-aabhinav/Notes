# `apps/api/src/routes/lab.ts`

## `POST /api/lab/runs`
- `requireAuth` (any logged-in role) + rate limit `labPerUser` (10/min per user;
  each run can be 500 × 4 claims).
- Body validated with `labRunSchema` (`slotId`, `strategy` or `'all'`, `requests` 2–500).
- **Streaming**: the first `emit` sets status 200, `Content-Type:
  application/x-ndjson`, `Cache-Control: no-cache`, `X-Accel-Buffering: no`
  (asks proxies like nginx not to buffer), `flushHeaders()`; each event is
  `res.write(JSON + '\n')`. Ends with `{"type":"done"}`.
- **Errors**: before anything was streamed, re-throw → normal JSON error with
  the right status (409 SLOT_NOT_FREE, LAB_BUSY…). After streaming started the
  status is already 200, so the error goes as a line `{"type":"error","message"}`.
  Unknown errors are logged, and the client gets a generic message.

## Interview question
*Why can't you send a 409 halfway through?* HTTP sends the status line first;
once headers are flushed it's fixed. Streaming protocols put errors in the body.
