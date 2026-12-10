# M4 API tests

- `jobs.test.ts` (13): handlers directly on the test DB (see handlers walkthrough).
- `waitlist.test.ts` (14): see waitlist service walkthrough.
- `producer.test.ts` (6): fake queues; times, ids, skips, Redis down, timeout.
- `admin-jobs.test.ts` (5): real BullMQ queues under a random prefix; a worker
  that always throws makes a real failed job; list, admin-only, 503 without
  queues, retry → waiting, retry again → 409, unknown job 404, unknown queue 400.
- `helpers/waitlist-day.ts`: a doctor working 10:00–10:30 daily (2 slots), so
  a day is easy to fill; patients logged in by creating sessions directly.
- Time travel in tests: instead of waiting 5/15 minutes, SQL moves
  `expires_at` into the past. Fast and deterministic.
