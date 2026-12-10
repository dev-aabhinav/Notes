# `apps/api/src/jobs/producer.ts`

## Purpose
How the API (and jobs themselves) put cards on the to-do lists. Callers say
**what happened**, the producer decides which jobs that means:

| Event | Jobs queued |
|---|---|
| `holdCreated` | `expire-hold`, delayed until expiry + 1 s |
| `appointmentBooked` | `reminder_24h` and `reminder_1h`, delayed (skipped if their time has passed) |
| `slotFreed` | `promote` (waitlist) now |
| `offerCreated` | `waitlist-offer` notification now + `expire-offer` delayed 15 min |

## The most important rule: called AFTER COMMIT, never throws
Routes call the producer only after the transaction committed. Why after?
If we queued inside the transaction and it rolled back, the worker would act
on something that never happened.

Why never throw? If Redis is down, the booking **already happened**. Failing
the request would tell the patient "error" for a booking that exists.
`safely()` wraps every enqueue with a 2 s `withTimeout` and logs failures.

What repairs a lost job? Nothing about **correctness** needs it (holds expire
by `expires_at`), and the sweep (every minute) + reminder reconcile (hourly)
re-do the tidy-up. The fully-safe alternative is a **transactional outbox**
(ADR 0016): write the job into a Postgres table in the same transaction, a relay
moves it to Redis. Not needed here, and a great interview "what would you
change at scale" answer.

## `delay` and the +1 s
BullMQ delayed jobs sit in a Redis sorted set until their time. +1 s margin so
the database clock (which decides expiry) agrees the hold has expired; if the
job still runs early it returns `not_expired_yet` and the sweep catches it.

## `scheduleReminders(queues, id, startsAt, now)`
For each kind: `sendAt = startsAt - lead`; skip if `sendAt <= now` (a booking
made 3 h ahead gets only the 1 h reminder; 30 min ahead gets none: "your
appointment is in 24 hours" would be wrong). `now` is a parameter so tests are deterministic.

## `createQueues(connection, prefix)`
One BullMQ `Queue` per name, sharing one Redis connection. `prefix`
namespaces all keys; tests use a random prefix so runs never collide.

## `createRecordingProducer()`
Test double: records calls instead of queueing. API tests assert "cancel asked
for promotion of slot X" without a worker.

## Tests
`producer.test.ts`: reminder times and ids; past reminders skipped; hold expiry
delay ≈ 5 min; offer queues both jobs; Redis down → resolves + logs; hanging
Redis → gives up after the timeout.
