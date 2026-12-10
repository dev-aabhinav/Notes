# `apps/api/src/waitlist/service.ts`

*Clinic analogy:* the day is full, your name goes on the waiting list. Someone
cancels → the receptionist phones the first name and **keeps the chair for
them for 15 minutes**. No answer → rub it out, phone the next name.

## `joinWaitlist(patient, doctor, date)`
One query counts the doctor's upcoming slots on that **clinic-local** day
(`(s.starts_at AT TIME ZONE c.timezone)::date = date`) and how many are
bookable (`count(*) FILTER (WHERE bookableSlot)`). LEFT JOIN so a doctor with 0
slots still returns a row (and an unknown doctor returns none → 404).
- 0 slots → 409 `NO_SLOTS_THAT_DAY`; free slots → 409 `SLOTS_AVAILABLE` (just book).
- Insert; 23505 from `waitlist_one_active_entry` → 409 `ALREADY_ON_WAITLIST`.
Known small window: a slot freed between the check and the insert isn't
offered to this patient (they could book it directly). Documented trade-off.

## `promoteWaitlist(slotId)` (the worker calls this)
1. `SELECT id FROM slots … FOR UPDATE`: lock the slot; promotions and bookings
   of this slot take turns.
2. Read state **in a new statement** (fresh snapshot after waiting: the M3
   pessimistic lesson). Not bookable → `slot_unavailable`.
3. First waiting entry for doctor + local date `ORDER BY created_at, id`
   **`FOR UPDATE SKIP LOCKED`**: if another promotion (different slot, same
   day) is offering to that patient right now, skip them instead of waiting,
   so one patient doesn't get two offers. None → `no_one_waiting`.
4. Release expired holds, `insertHold(…, WAITLIST_OFFER_MINUTES)`, mark slot
   held, entry → `offered` with slot, hold and expiry.
Running twice for the same slot is harmless: run 2 finds the slot held.
Tested: 5 simultaneous promotions → exactly 1 offer.

## `acceptOffer(entryId, patientId)`
Lock **my** entry (`patient_id = me`, so another patient's id → 404). Not
`offered` → 409 `OFFER_NOT_ACTIVE`; expired → **410**. Then
`confirmHoldInTransaction` (M3's confirm logic, same transaction), which also
flips the entry to `accepted`. Two simultaneous accepts: the second waits on the
row lock, then sees `accepted` → 409. Tested: exactly one appointment.

## `expireOffer(entryId)` / `cancelWaitlistEntry` → `closeOffer`
`closeOffer`: status → expired/cancelled and **`offer_expires_at = NULL`**
(the 0005 CHECK says only `offered` rows may have slot+expiry), release the
hold, `freeSlotIfUnused`; returns the slot if freed so the caller queues the
next promotion. `expireOffer` only acts if still `offered` AND past expiry,
so a late, early or duplicate job is harmless.

## "Prevent multiple patients from accepting the same offer"
Four layers: the offer belongs to one patient (lookup by patient id); a unique
index allows one live offer per slot; the slot is held in that patient's name
(nobody else can claim it); row lock on the entry serialises double clicks.

## Tests (`waitlist.test.ts`, 14)
Join rules; first-come order; reserved slot can't be stolen; only the offered
patient can accept; simultaneous accepts → 1 appointment; 5 simultaneous
promotions → 1 offer; expired → 410 and next patient offered; not-yet-expired
untouched; leaving or releasing the hold passes it on.
