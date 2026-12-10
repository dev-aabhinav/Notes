# `apps/api/src/jobs/handlers.ts`

## Purpose
What each job **does**. Plain async functions taking `deps` (db, producer,
notifier, horizon), so tests call them directly on the test database with no
Redis or worker. `processors.ts` connects them to BullMQ.

## The rule every handler follows: idempotent
BullMQ guarantees **at least once**: a worker can finish the work and crash
before telling Redis, so the job runs again. So each handler locks/re-reads
the current state and does nothing if the work is already done.
*Clinic analogy:* the assistant checks the register before acting on a to-do
card, because someone may have handled it already.

## Holds
- **`expireHold(holdId)`**: lock the hold (`FOR UPDATE`). Released already
  (confirmed / patient released / swept) → `already_done`. Not expired yet
  (job early) → `not_expired_yet`. Else set `released_at`, `freeSlotIfUnused`,
  and **after commit** `producer.slotFreed` so the waitlist gets a chance.
- **`sweepExpired()`** (every minute, the safety net): first expired **offers**
  (via `expireOffer`, so their entries close properly), then **one UPDATE**
  releasing all expired holds `RETURNING slot_id`, then frees each slot. Covers
  every lost delayed job. Returns counts (visible as the job's result).

## Reminders
- **`sendReminder({appointmentId, kind})`**: one query joins appointment, slot,
  patient (timezone), doctor name. Not found / not `booked` / in the past →
  `skipped` with the reason. *This is how cancellation "removes" reminders:
  they still fire but do nothing.* Otherwise build the message (time shown in
  the **patient's timezone** via `formatLocal`, "Demo only" note) and `notifier.send`.
- **`scheduleUpcomingReminders()`** (hourly): every booked appointment in the
  next 25 h → `producer.appointmentBooked`. Fixed job ids make this a no-op
  when jobs exist; it re-creates reminders lost while Redis was down.

## Waitlist
- **`promote(slotId)`** → `promoteWaitlist`; if an offer was made → `offerCreated`.
- **`expireOfferJob(entryId)`** → `expireOffer`; freed slot → `slotFreed` (next patient).
- **`notifyOffer(entryId)`**: separate job from promote on purpose. If the
  email failed inside `promote`, the retry of promote would find the slot
  already held, do nothing, and the patient would never hear. Separate job →
  only the email is retried.

## Maintenance
- **`generateDailySlots`**: `generateSlots` from yesterday to horizon + 1
  (idempotent via `ON CONFLICT DO NOTHING`).
- **`purgeIdempotencyKeys`**: delete keys older than 24 h.

## Pattern to notice
"Do DB work in a transaction, return what happened, queue follow-ups after"
appears in every handler. Queueing inside the transaction could let the next
job read the old state (not yet committed).

## Tests (`apps/api/test/jobs.test.ts`, 13)
Expire / not yet / confirmed; sweep releases only expired + second run is a
no-op; sweep closes a lost offer; reminder email+SMS once, rerun sends nothing,
1 h is separate; cancelled skipped; email outage throws and the retry sends;
SMS failure retry sends only SMS; booking queues reminders + hourly re-queue;
offer notification once; slot generation idempotent; purge only old keys.

## M5
`JobDeps.cache`: jobs change slots too, so expireHold, sweep, promote and
expireOffer invalidate the slot's doctor; nightly generation bumps the global
version if it inserted anything. The worker uses the same Redis keys as the API.
