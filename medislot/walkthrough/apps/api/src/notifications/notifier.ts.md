# `apps/api/src/notifications/notifier.ts`

## Purpose
`notifier.send({userId, kind, appointmentId | waitlistEntryId, subject, text})`:
send one notification over every channel the user has (email always, SMS if a
phone exists), **at most once per channel**. Returns the channels sent *this time*.

## Flow, per channel, one at a time
1. `SELECT 1 FROM notification_log WHERE kind, channel, subject-id` → already
   sent → skip.
2. `deliver()` → throws on provider error → whole job fails → retried.
3. `INSERT … ON CONFLICT DO NOTHING` into `notification_log`.

Sequential on purpose: email ok + SMS fails → retry skips email, tries SMS.

## The honest gap (interview gold)
Crash **after** step 2, **before** step 3 → the retry sends that message
again. This is the classic **exactly-once delivery is impossible** problem:
"send" and "record" are in two different systems (provider, Postgres) with no
shared transaction. Options: accept at-least-once (we do, documented), or pass
an idempotency key to the provider if it supports one.

## `formatLocal(at, timeZone)`
`Intl.DateTimeFormat('en-IN', {timeZone, …})` → "Fri, 11 Dec, 9:00 am".
Stored UTC, converted only at the edge, using the **patient's** `users.timezone`.

## Tests
In `jobs.test.ts`: once per channel, rerun sends nothing, partial failure retry.
