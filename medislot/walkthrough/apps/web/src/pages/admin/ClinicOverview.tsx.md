# `apps/web/src/pages/admin/ClinicOverview.tsx`

## Purpose
The clinic admin's front page: clinic details, every booking for a chosen day, cache stats.

- `GET /api/admin/clinic` (name, address, timezone, doctor count).
- **Bookings**: `DateStrip` (yesterday + week) → `GET /api/admin/bookings?date=`
  in a table that scrolls sideways on phones (`overflow-x-auto`, `min-w`) instead of squashing.
- **Clinic details** form: `updateClinicSchema`, `PATCH /api/admin/clinic`, then reload the header.
- **Availability cache** card: `GET /api/admin/cache-stats` → hit rate,
  hits/misses, errors. Note on screen: counted **per API server since it started**.

*Clinic analogy:* the practice manager's desk: today's book for every doctor,
the clinic's sign, and how often the whiteboard saved a trip to the register.
