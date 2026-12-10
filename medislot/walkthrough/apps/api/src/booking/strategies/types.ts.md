# `apps/api/src/booking/strategies/types.ts` and `index.ts`

## Purpose
The one interface every double-booking strategy implements:

```ts
interface BookingStrategy {
  name: 'pessimistic' | 'optimistic' | 'constraint' | 'serializable';
  claimSlot(db, { slotId, patientId }): Promise<ClaimResult>;
}
```

**Claiming** = putting the 5-minute hold on a slot: the contested moment when
hundreds may click the same slot. Exactly one must win. The strategies differ
only in *how* the winner is decided.

## `ClaimResult`
A **discriminated union** (the `ok` field tells TypeScript which shape you have):
- `{ ok: true, holdId, expiresAt, attempts }`
- `{ ok: false, reason, attempts }` where `reason` is
  - `unavailable`: we looked and it was taken/booked/past,
  - `conflict`: we lost a race that the mechanism detected (version mismatch,
    unique violation, retries exhausted),
  - `not_found`.
Both `unavailable` and `conflict` become `409 SLOT_UNAVAILABLE` for the user;
the benchmark counts them separately to show *how* each strategy rejects.
`attempts` is >1 only for serializable (retries).

## Why an interface
The **Strategy pattern**: the booking route calls `strategy.claimSlot(...)`
without knowing which one is configured. `index.ts` maps names to
implementations (`strategies['optimistic']`), so `BOOKING_STRATEGY`, the
benchmark and the Concurrency Lab (M6) can switch at runtime. Same tests run
against all four (`describe.each(STRATEGIES)`).
