# `server/src/middleware/errors.ts`: 404 and error handlers

## What this file is for

Two "last desk" middlewares: one answers requests no route handled (404), one catches errors so the
client always gets a consistent JSON error and the server never leaks internals.

**Hostel analogy.** The "wrong counter" desk at the end of the corridor, and the supervisor who
steps in when a clerk faints mid-form: apologises politely to the student ("something went wrong")
and writes the real details in the incident book (the server log), never showing the student the
book.

## Concepts first used here

### Error-handling middleware
Express treats a function with **exactly four parameters** `(err, req, res, next)` as an error
handler. It is skipped for normal requests and called when a route throws (Express 5 also catches
rejected promises from async handlers) or calls `next(err)`.

### Consistent error shape
Every error response looks like `{ error: { code, message } }`. The frontend can then handle errors
with one piece of code: `code` is for programs (switch on it), `message` is for humans.

## Block by block

```ts
export const notFound: RequestHandler = (req, res) => {
  res.status(404).json({ error: { code: 'NOT_FOUND', message: `No route for ${req.method} ${req.path}` } });
};
```
`RequestHandler` is Express's type for a normal middleware, so TypeScript knows the types of `req`
and `res`. `req.path` excludes the query string.

```ts
export const errorHandler: ErrorRequestHandler = (err, _req, res, _next) => {
  console.error(err);
  res.status(500).json({ error: { code: 'INTERNAL', message: 'Something went wrong' } });
};
```
- `_next` is unused but **must stay**: if the function had 3 parameters, Express would treat it as a
  normal middleware and never pass errors to it.
- We log the full error server-side but send a generic message: stack traces and database error
  messages can reveal file paths, library versions and query structure to an attacker.
- M1 extends this: known errors (`AppError` with a status and code, Zod validation errors → 400)
  will return their own status and safe message; only unknown errors stay a generic 500.
- `console.error` will be replaced by a structured logger (pino) in M1.

## Tests

- 404 shape: `health.test.ts` "unknown routes get a JSON 404".
- 500 path: no route can throw in M0; a test arrives in M1 with the first routes that can fail.

## What would break if we removed…

| Part | Effect |
|---|---|
| `_next` parameter | Express no longer recognises it as an error handler; errors get Express's default HTML page with a stack trace in development |
| `notFound` | unknown URLs return HTML, breaking the client's error handling |
