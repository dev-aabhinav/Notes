# `db/migrations/0005_waitlist_idempotency.sql`

## `waitlist_entries`
**Clinic analogy:** the "call me if someone cancels" list at the desk.

- `wanted_date date`: the clinic-local day the patient wants.
- `status`: waiting → offered → accepted / expired; or cancelled.
- `CHECK ((status = 'offered') = (offered_slot_id IS NOT NULL AND offer_expires_at IS NOT NULL))`:
  an offer always has a slot and a deadline; nothing else has them.
- `waitlist_one_active_entry`: a patient can't queue twice for the same doctor
  and day while waiting/offered.
- `waitlist_one_offer_per_slot`: **one live offer per freed slot**, so two
  patients can never both be offered (and accept) the same slot. Brief requirement.
- `waitlist_queue_idx (doctor_id, wanted_date, created_at) WHERE status = 'waiting'`:
  "first in line" = oldest `created_at`. A partial index containing only waiting rows stays small.

## `idempotency_keys`
**Clinic analogy:** you phone to book, the line drops, you call back. The
receptionist checks the reference number you gave the first time and says
"you're already booked", instead of booking you twice.

**Idempotent** = doing it twice has the same effect as doing it once.

- Client sends a random `Idempotency-Key` header with a booking request (M3).
- `PRIMARY KEY (user_id, key)`: keys are per user, so users can't collide
  or read each other's saved responses.
- `request_hash`: the same key with a *different* body is an error, not a replay.
- `response_status`/`response_body` NULL = first request still running. A
  concurrent duplicate sees that and gets "in progress" instead of booking again.
- `CHECK (length(key) BETWEEN 8 AND 100)`: rejects trivial or huge keys.
