# `db/migrations/0006_jobs_notifications.sql`

What the M4 background jobs need from the database. Three changes.

## 1. `users.phone`
Optional, with a CHECK for international format (`+` then 8–15 digits). Used
only by the **mock** SMS sender. Seeded patients get obviously fake numbers
(`+91000000000N`). *Remove the CHECK and junk like "call me" gets stored and
the SMS provider fails later, far from the cause.*

## 2. `waitlist_entries.offered_hold_id`
**The key design choice of the waitlist.** When a slot is offered to a waiting
patient, we create a normal `slot_holds` row in their name with a 15-minute
expiry, and link it here.

*Clinic analogy:* the receptionist pencils the waitlisted patient's name on the
sticky note for that chair, exactly like a normal hold, just for longer.

Because it's an ordinary hold, everything from M1/M3 protects it with zero new
rules: the partial unique index (one active hold per slot), `bookableSlot()`
(hides it from search), all four strategies (refuse to claim it). Accepting =
confirming that hold. `ON DELETE SET NULL`: deleting a hold never deletes waitlist history.

## 3. `notification_log`
One row per notification actually sent: who, about what (an appointment OR a
waitlist entry, enforced by `CHECK ((appointment_id IS NULL) <> (waitlist_entry_id IS NULL))`
which is XOR), which kind (`reminder_24h`, `reminder_1h`, `waitlist_offer`), which channel.

Two **partial unique indexes**: one row per (appointment, kind, channel) and per
(entry, kind, channel). This is how "send at most once" is made race-proof:
jobs can run twice (BullMQ is at-least-once), and even two copies running at
the same moment can't both record a send.

Why per **channel**? If email succeeds and SMS fails, the retry must send only
the SMS. One row per notification (not per channel) would resend the email.

## What would break
- No `offered_hold_id`: accept/expire couldn't find the offer's hold; we'd
  need a separate "reserved for waitlist" mechanism and new locking rules.
- No unique indexes on the log: a retried reminder job sends duplicates.
