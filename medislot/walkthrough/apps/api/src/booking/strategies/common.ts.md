# `apps/api/src/booking/strategies/common.ts`

Shared building blocks, so the four strategies differ only in their locking idea.

- **`readSlot(db, slotId)`**: one query returning `status`, `version`,
  `isFuture`, `hasActiveHold` (unreleased AND `expires_at > now()`), `isBooked`.
  Never locks (see pessimistic.ts for why locking is a separate statement).
- **`isClaimable(state)`**: future, status `available` or `held`, no active
  hold, not booked. `held` with an expired hold counts as free: the sticky
  note ran out even if nobody peeled it off yet.
- **`releaseExpiredHolds`**: sets `released_at = now()` on expired, unreleased
  holds of this slot, so the partial unique index lets a new hold in.
- **`insertHold`**: `expires_at = now() + make_interval(mins => 5)`, using the
  **database clock**. Several API servers with slightly different clocks still
  agree on expiry.
- **`markSlotHeld`**: `status = 'held', version = version + 1`. Every write to
  a slot bumps `version` so optimistic locking can detect it.
- **`PG` codes**: `23505` unique violation, `40001` serialization failure,
  `40P01` deadlock. `pgCode(err)` reads `err.code` safely.

## M4 additions
- `insertHold(…, minutes = HOLD_MINUTES)`: waitlist offers pass 15.
- `freeSlotIfUnused(db, slotId)`: `status held → available` only if no live
  hold and no booked appointment; returns whether it changed, so callers only
  queue a promotion when a slot really became free.
