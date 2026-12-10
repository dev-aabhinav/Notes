# `packages/shared/src/lab.ts`

Concurrency Lab contract between API and browser.
- `LAB_MAX_REQUESTS = 500`; `labRunSchema`: `slotId`, `strategy` (any of the four or `'all'`), `requests` 2–500.
- `LabOutcome`: success / unavailable / conflict / error.
- `LabEvent`: a **discriminated union** on `type` (start, progress, result,
  done, error); `switch`/`if` on `e.type` lets TypeScript know which fields exist.
- `LabStrategyResult`: counts, attempts, wall time, throughput, latency
  percentiles, and the DB-checked `activeHoldsAfter`, `bookedAfter`, `doubleBookings`.
