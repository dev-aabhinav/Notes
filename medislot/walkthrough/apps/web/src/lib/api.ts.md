# `apps/web/src/lib/api.ts`

## Purpose
The **only** place the web app talks to the API. Every page calls `api()`, so
JSON, errors and idempotency keys work the same everywhere.

*Clinic analogy:* the single window between the waiting room and the
receptionist. Everyone queues at the same window and gets answers in the same format.

## Line by line
- `class ApiError extends Error` with `status`, `code`, `details`, `retryAfter`.
  Fields are declared and assigned in the constructor body (no TypeScript
  "parameter properties": Node's type stripping, `erasableSyntaxOnly`, forbids them).
- `api<T>(path, { method, body, idempotencyKey, signal })`:
  - Sets `Content-Type: application/json` only when there is a body.
  - Sets `Idempotency-Key` when given (booking writes require it, 400 otherwise).
  - `credentials: 'same-origin'`: send the session cookie. Paths are relative
    (`/api/...`), so the browser talks to its own host; Vite (dev) or the host's
    rewrite rule (M8) forwards to the API. **No CORS needed.**
  - `fetch` throws only on network failure → `ApiError(0, 'NETWORK', …)`.
    `AbortError` is re-thrown untouched (a cancelled request is not an error to show).
  - `204` → `undefined`. Otherwise parse JSON (`.catch(() => null)` for empty/HTML bodies).
  - `!res.ok` → `toApiError(...)`. Note: `fetch` does **not** throw on 4xx/5xx; you must check `res.ok`.
- `toApiError(status, body, retryAfterHeader)`: reads the API's standard
  `{ error: { code, message, details } }` and the `Retry-After` header (seconds) from 429s.
- `errorMessage(err)`: the sentence for red boxes. 429 → "Please wait N seconds".
  Unknown errors → generic text (never dump a stack trace on a user).
- `newIdempotencyKey()` = `crypto.randomUUID()` (built into browsers and Node).

## Why not axios?
`fetch` is built in; axios would add a dependency for interceptors we don't need.

## Tests
`api.test.ts`: error parsing, odd bodies, Retry-After message, headers sent,
network failure = status 0, 204.

## Interview questions
- *Why does the frontend call `/api` on its own origin?* Cookie is SameSite=Lax
  and HttpOnly; same origin means it's sent automatically, and there's no CORS preflight.
- *What does fetch do on a 500?* Resolves normally; you must check `res.ok`.
