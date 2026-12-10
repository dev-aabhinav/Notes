# `apps/api/src/routes/bookings.ts`

Patient booking API under `/api/bookings` (role `patient` only).

| Route | Idempotency key | Calls |
|---|---|---|
| `POST /holds` | required | `strategy.claimSlot` (configured by `BOOKING_STRATEGY`) |
| `POST /holds/:id/confirm` | required | `confirmHold` |
| `DELETE /holds/:id` | not needed (DELETE is naturally idempotent) | `releaseHold` |
| `GET /appointments` | – | `listMyAppointments` |
| `POST /appointments/:id/cancel` | required | `cancelAppointment` |
| `POST /appointments/:id/reschedule` | required | `rescheduleAppointment` |

- `const once = idempotent(deps)` is added per route, so only state-changing
  routes need the header.
- `claimSlot` results map to HTTP: ok → 201; not_found → 404; unavailable or
  conflict → 409 `SLOT_UNAVAILABLE` (the user doesn't need to know which).
- Cancel and reschedule are `POST …/cancel` rather than `DELETE`: the
  appointment isn't deleted, it changes state and keeps its history.
- All ids validated as UUIDs (bad id → 400, not a Postgres 500).

## M4 changes
After each successful change the route calls the job producer (after commit):
hold → `holdCreated` (expiry job); confirm and reschedule →
`appointmentBooked` (reminders); release, cancel, reschedule → `slotFreed`
(waitlist promotion). Cancelled appointments' reminders stay queued but skip
themselves (they re-check the status).

## M5
- `limited` (30 writes/min per patient) runs **before** idempotency, so a
  flood is refused before each request costs a DB write. `once = [limited, idempotent]`, spread into routes.
- `wipe(...slotIds)` → `cache.invalidateSlots` after every change (hold,
  confirm, release, cancel, reschedule with both slots).
