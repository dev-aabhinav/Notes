# `apps/api/test/strategies.test.ts` and `bookings.test.ts`

## strategies.test.ts
`describe.each(STRATEGIES)` runs the same 6 tests against all four strategies
(24 tests), straight against the database (no HTTP):
1. **30 concurrent claims** on one slot (`Promise.all`) → exactly 1 `ok`, 1
   unreleased hold row in the DB, slot `held`. This is the core rule as a test.
2. Already held → refused (`unavailable`, or `conflict` for constraint).
3. Expired hold → another patient can claim it (no cleanup job needed).
4. Booked slot → refused.
5. Unknown slot → `not_found`.
6. Failure mid-transaction (patient id that violates the FK) → whole
   transaction rolled back, slot still `available`, version unchanged.

Concurrency tests can pass by luck, so they were run 3 times in a row (24/24
each) and CI runs them on every push. Test 1 is what caught the pessimistic bug.

## bookings.test.ts
HTTP level with Supertest and real sessions: hold → confirm → list; expiry
(410, then another patient takes it); foreign hold 404; double confirm 409;
release; role checks (doctor 403); cancel + rebook; reschedule success, taken
target, **simultaneous swap** (both 409, no deadlock 500), different doctor;
idempotency (missing key, replay, 5 simultaneous identical requests, reused key
with other body → 422, same key across users).

Expiry is tested by setting `expires_at` into the past in SQL rather than
waiting 5 minutes: fast, deterministic tests.
