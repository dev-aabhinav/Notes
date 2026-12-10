# `apps/api/src/middleware/idempotency.ts`

## Purpose
Make retries of state-changing requests safe. **Idempotent** = doing it twice
has the same effect as once.

*Clinic analogy: you phone to book, the line drops, you call back with the same
reference number. The receptionist reads you the same answer instead of booking twice.*

## Flow
1. Validate the `Idempotency-Key` header (8–100 chars) → else 400.
2. `requestHash = sha256(method + url + JSON body)`.
3. `INSERT (user_id, key, request_hash) ON CONFLICT DO NOTHING RETURNING key`:
   - Row returned → **we own the key**. Continue to the route.
   - No row → the key exists:
     - different hash → `422 IDEMPOTENCY_KEY_REUSED`
     - `response_status IS NULL` → still running → `409 REQUEST_IN_PROGRESS`
     - else → replay saved status + body, header `Idempotent-Replayed: true`.
4. **Wrap `res.json`** so that, when the route (or the error handler) responds,
   we first save `status + body` to the row, then send. Saving *before*
   sending matters: if we sent first and crashed, the client's retry would run
   the booking again.
5. 5xx → delete the key instead: a server error isn't a real answer, so a retry should run again.

## Why the primary key makes it safe
`(user_id, key)` is the primary key, so two identical requests arriving
together can't both insert: one owns it, the other sees "in progress". Same
"let the constraint arbitrate" idea as booking. Keys are per user, so users
can't collide or read each other's saved responses.

## Notes
- 4xx answers (e.g. `SLOT_UNAVAILABLE`) are saved and replayed too: the answer
  to "this request" doesn't change on retry.
- Must run after `requireRole` (needs the user).
- Old keys are never deleted yet; a cleanup job (M4) will purge keys older than 24 h.

## Tests
Missing header → 400; retried confirm with same key → identical body + replay
header, still 1 appointment; 5 simultaneous identical holds → exactly 1 hold
row; same key, different slot → 422; same key from two users → independent.
