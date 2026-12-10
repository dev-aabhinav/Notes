# Web unit tests (`apps/web/src/lib/*.test.ts`)

Run with `npm test` (Vitest project `web`, Node environment: these are plain
functions, no browser needed). 21 tests in 6 files:

| File | What it proves |
| --- | --- |
| `format.test.ts` | rupees from paise; date maths across month/year ends; "today" differs by timezone; local midnight in Kolkata, UTC, New York winter and summer |
| `countdown.test.ts` | seconds left rounds up and never goes negative; m:ss |
| `api.test.ts` | error body → ApiError; odd bodies; Retry-After message; JSON + Idempotency-Key headers sent (`vi.stubGlobal('fetch', …)`); network failure = status 0; 204 |
| `lab-stream.test.ts` | NDJSON split across chunks, even inside a ₹; last line without newline |
| `form.test.ts` | shared Zod schemas → field errors; overlap error on the right row; parsed output |
| `health.test.ts` | (M0) readiness description |
