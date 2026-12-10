# `packages/shared/src/booking.ts`

- `HOLD_MINUTES = 5`: one constant used by the API (hold expiry) and later the
  UI countdown, so they can't disagree.
- `STRATEGIES` / `strategySchema`: the four strategy names (used by env
  validation, tests via `describe.each`, benchmark, Concurrency Lab).
- `createHoldSchema { slotId: uuid }`, `rescheduleSchema { newSlotId: uuid }`.
- `idempotencyKeySchema`: string 8–100 chars.
- `HoldDto`, `AppointmentDto`: response shapes for the frontend.
