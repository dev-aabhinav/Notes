# `server/src/middleware/errors.ts`: 404 and error handlers (updated M1)

## What this file is for

Two "last desk" middlewares: `notFound` answers requests no route handled (404); `errorHandler`
turns every thrown error into a consistent JSON response without leaking internals.

**Hostel analogy.** The "wrong counter" desk, and the supervisor who handles any problem: for
known problems hands over the right pre-printed slip; for unexpected ones says "something went
wrong" and writes the details in the internal incident book (logs).

## Concepts

- **Error-handling middleware:** Express recognises **exactly four parameters** `(err, req, res, next)`.
  `_next` is unused but must stay, or Express treats it as normal middleware.
- **Express 5:** errors thrown in async handlers (rejected promises) reach this handler automatically.
- **Type guard:** `function isBodyParserError(err): err is { status; type }` returns a boolean, and
  the `err is ...` return type tells TypeScript that inside `if (isBodyParserError(err))`, `err` has those fields.

## `errorHandler` decision order

| Error | Response |
|---|---|
| `AppError` | its own status, `{ code, message }` |
| `ZodError` (a `schema.parse` failed) | 400 `VALIDATION_FAILED` + `details: [{ path, message }]` for form fields |
| body-parser `entity.parse.failed` | 400 `INVALID_JSON` |
| body-parser `entity.too.large` | 413 `PAYLOAD_TOO_LARGE` |
| anything else | log full error via `req.log.error` (pino-http per-request logger), 500 `INTERNAL`, generic message |

Why the generic 500: messages and stacks can reveal file paths, library versions and query shapes.

## Tests

ZodError → 400 with field paths (`auth.signup.test.ts` "rejects invalid input"); bad JSON → 400
(`INVALID_JSON` test); AppErrors throughout the auth suites; 404 in `health.test.ts`. The 500
path has no route that triggers it deliberately; it's covered by design (no AppError → generic).

---

## Updated in M2: upload errors

```ts
if (err instanceof MulterError) {
  const tooLarge = err.code === 'LIMIT_FILE_SIZE';
  res.status(tooLarge ? 413 : 400).json({ error: { code: tooLarge ? 'FILE_TOO_LARGE' : 'INVALID_UPLOAD', ... } });
}
```
multer throws `MulterError` when a limit is crossed. `413 Payload Too Large` for size; everything
else (an unexpected field name, two files) is the client's mistake → `400 INVALID_UPLOAD`. Without
this branch, these would fall through to the generic `500`, wrongly telling the client the server broke.

---

## Updated in M3
A third multer case: more files than allowed (`LIMIT_FILE_COUNT`) or a file in an unexpected
field (`LIMIT_UNEXPECTED_FILE`) → `400 TOO_MANY_FILES`. The three outcomes are picked with a
nested conditional that returns a `[status, code, message]` tuple, then one `res.json`.
