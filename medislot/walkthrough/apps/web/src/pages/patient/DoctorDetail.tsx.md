# `apps/web/src/pages/patient/DoctorDetail.tsx`

## Purpose
One doctor's calendar and the booking flow. The most important page.

*Clinic analogy:* standing at the desk with the appointment book open:
pick a line, the receptionist pencils you in for five minutes, you confirm and it goes in pen.

## The flow (the API's two steps)
1. **Pick a free slot** → `POST /api/bookings/holds` (with an Idempotency-Key via `useIdempotent`).
   - Success → `HoldPanel` with the countdown.
   - **409** → "Sorry, someone just took that slot" and the grid reloads.
     This is the core rule seen from the UI: the database said no, cleanly.
   - Not logged in → go to login, then come back here (`state.from`).
2. **Confirm** → `POST /holds/:id/confirm` → `/appointments` with a "Booked!" message.
   **410** (expired) → message, hold cleared, pick again.
- **Let it go** → `DELETE /holds/:id` (best effort; if it fails the hold just expires).

## Days and timezones
Days are the **clinic's** days: "today" is `todayIn(clinic tz)`, 14 days shown.
The chosen day is in the URL (`?date=`, `replace: true` so day clicks don't flood history).

## Waitlist
If every slot of the day is taken, patients see **Join the waitlist for <date>**
→ `POST /api/waitlist` (idempotent). Success explains the 15-minute offer.

## Reschedule mode (`?reschedule=<appointmentId>`)
No hold: picking a slot just selects it; **Move my appointment here** →
`POST /appointments/:id/reschedule` (one atomic transaction on the server:
the old slot is only freed if the new one is won).

## Other roles
Doctors/admins can browse but the grid is disabled with "Only patient accounts can book".

## States
Doctor loading/error via `AsyncView`; slots have their own spinner / error with retry / "No hours on this day".
