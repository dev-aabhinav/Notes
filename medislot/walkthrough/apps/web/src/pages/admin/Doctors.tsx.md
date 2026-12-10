# `apps/web/src/pages/admin/Doctors.tsx`

## Purpose
List, add and edit the clinic's doctors.

- List: `GET /api/admin/doctors` (fee, slot length, upcoming appointment count).
- **Add**: `createDoctorSchema` (name, email, first password, specialty, fee, slot length 10/15/20/30/60, bio)
  → `POST /api/admin/doctors` (server creates login + profile in one transaction; 409 if email taken).
- **Edit**: sends **only changed fields** (PATCH = partial update). If slot
  length changes, a warning explains free future slots will be rebuilt (booked
  ones stay); the result message shows removed/created counts.
- **Money**: people type rupees ("499.5"), the API takes whole paise:
  `toPaise = Math.round(Number(text) * 100)`. `Math.round` removes float noise
  (499.5 × 100 might be 49949.999…). Empty → NaN → validation error.
