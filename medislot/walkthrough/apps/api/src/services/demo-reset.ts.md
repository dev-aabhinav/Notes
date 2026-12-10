# `apps/api/src/services/demo-reset.ts` (M9)

`resetDemo({ db, cache, horizonDays })`: `seed()` (TRUNCATE + fake data, **one
transaction**, so a request mid-reset sees all-old or all-new data) then
`cache.invalidateAll()` (no stale calendars). Shared by the button
(routes/demo.ts) and the nightly script (scripts/demo-reset.ts), so the two can never drift apart.
Job queues are left alone: jobs carry ids, and handlers skip rows that no longer exist.
