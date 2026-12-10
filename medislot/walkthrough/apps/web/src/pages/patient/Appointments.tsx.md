# `apps/web/src/pages/patient/Appointments.tsx`

## Purpose
The patient's bookings and waitlist entries.

## Details
- Loads appointments and waitlist in parallel.
- Flash message from the previous page (`location.state.booked/rescheduled`).
- **Upcoming** (booked, in the future): Reschedule (link to the doctor page in
  reschedule mode) and **Cancel** (`POST …/cancel`, idempotent; cancelling frees
  the slot and the server may offer it to the waitlist).
- **Waitlist**: `WaitlistRow` shows waiting entries, or a live **offer** with
  its own countdown (15-minute hold) and **Accept** (`POST /waitlist/:id/accept`).
  **Leave waitlist** → `DELETE`.
- **Past and cancelled**: compact list with status badges.
- `act(rowId, success, fn)`: one helper for every row action: busy state on
  that row only, message, then reload the lists (the server is the truth after any change).
