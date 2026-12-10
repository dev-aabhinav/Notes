# M6 API tests

## `dashboards.test.ts` (8)
- Doctor's day lists that day's appointments with patient names; doctors only (patient → 403).
- Admin edits own clinic, input validated.
- Lists only my clinic's doctors.
- Creates a doctor **who can then log in**; duplicate email → 409.
- Rejects a decimal fee and an odd slot length (400).
- Edits a doctor; slot-length change rebuilds future slots; another clinic's doctor → 404.
- Clinic bookings for a day include mine, not other clinics'.

## `lab.test.ts` (5)
- Streams progress and a result with **exactly one winner for each of the 4 strategies** (zero double bookings).
- Leaves the slot free afterwards.
- Refuses a slot that's already taken (409 SLOT_NOT_FREE, before streaming).
- Validates input and needs a login.
- Load-test accounts cannot log in.

## Changed
`rate-limit.test.ts` adds `labPerUser` to its limits table.
Full suite after M6: 246 tests in 34 files (API, worker, shared, web unit) + 12 Playwright tests.
