# M4: Background jobs

**Code:** dev-aabhinav/medislot `1a1bfed` · **Tests:** 193 passing (25 files)

## What we built and why
Everything that has to happen **later** or **in the background**, in a separate
worker process using BullMQ on Redis:
- **Hold expiry**: a delayed job per hold + an every-minute sweep.
- **Reminders** 24 h and 1 h before (email to a Mailpit test inbox, mock SMS).
- **Waitlist**: join a full day; a freed slot is reserved for the first patient
  for 15 minutes; accept, or it expires and goes to the next patient.
- **Daily slot generation** (00:30 IST) and **idempotency-key cleanup**.
- **Retries** (5, exponential backoff), **failed-job list + admin retry**,
  **crash recovery** (stalled jobs), **graceful shutdown**.

*Clinic analogy:* the to-do lists on the reception wall and the assistant who
works through them, so the receptionist at the desk never has to stop serving
patients to phone someone about tomorrow.

## Key decisions (ADR 0016, 0017)
1. **Correctness never waits for a job.** Holds/offers expire by `expires_at`;
   jobs only tidy up and move things along. Redis down → no wrong booking.
2. **Queue after COMMIT; producer never throws.** A job never refers to
   rolled-back data; a Redis outage never fails a booking.
3. **Jobs carry ids; handlers are idempotent** (BullMQ is at-least-once). Fixed
   job ids stop duplicate scheduling; `notification_log` stops duplicate sends.
4. **Safety nets:** minute sweep (holds/offers), hourly reminder re-queue.
5. **A waitlist offer is a normal hold** in the patient's name. All existing
   double-booking guards protect it for free.
6. **Handlers live in the API package**; the worker is a thin runner.
7. **Mailpit + mock SMS**: nothing reaches a real person, nothing costs money.

## Trade-offs
- Commit→enqueue gap: a lost job is repaired within a minute/hour, not
  instantly. A transactional outbox would close it (more moving parts).
- Notifications are at-least-once: crash between send and record = one duplicate.
- Join-waitlist check vs insert has a tiny window (documented).
- Failed-jobs view is system-wide, shown to every clinic admin (demo simplification).
- Worker hosting cost is still open (free: run inside the API container;
  paid: Render Starter ~$7/mo). Decided in M8; nothing paid is used now.

## How to run
```bash
docker compose up -d --wait        # Postgres, Redis, Mailpit
npm run db:migrate && npm run db:seed
npm run dev:api
npm run dev:worker                 # emails: http://localhost:8025
```

## How to test
`npm test` (needs docker compose). Worker only: `npx vitest run --project worker`.
Smoke-tested by hand: booked a slot via the API → expire-hold and reminder jobs
appeared in Redis; promoting the reminder put an email in Mailpit (time shown
as 9:00 am IST) and a masked mock SMS in the log; cancelling ran `promote`
(`no_one_waiting`).

## 10 interview questions
1. **Why a separate worker process?** Isolation (slow emails can't slow
   bookings), independent scaling, and crash isolation. Same image, different command.
2. **What happens if Redis goes down?** Bookings still work (Postgres decides);
   enqueue errors are logged; expiry is by timestamp so slots free on time;
   when Redis returns, the sweep and hourly reminder job repair missed work.
3. **What delivery guarantee does BullMQ give, and how do you cope?**
   At-least-once. Handlers re-read and lock state, skip finished work; job ids
   dedupe scheduling; `notification_log` with unique indexes dedupes sends.
4. **Why queue after commit rather than inside the transaction?** Inside: a
   rollback leaves a job for something that never happened, or the job runs
   before commit and reads old data. After: the only risk is a lost job, which
   the safety nets repair. Outbox pattern closes it fully.
5. **How do retries and backoff work?** 5 attempts, delays 1/2/4/8 s; a
   thrown error = failed attempt; UnrecoverableError skips retries; final
   failures stay 14 days for admin review/retry.
6. **A worker is killed mid-job. What happens?** Its job lock stops being
   renewed; another worker's stalled check re-queues it; the idempotent
   handler finishes it once. Tested with SIGKILL on a child process.
7. **How does graceful shutdown work?** SIGTERM → `worker.close()` stops new
   jobs and waits for running ones → close connections; hard exit after 30 s.
8. **How do you stop two patients accepting the same waitlist offer?** The offer
   is a hold in one patient's name (unique active hold per slot), looked up by
   patient id, row-locked on accept; only one live offer per slot (unique index).
9. **How do you avoid sending a reminder for a cancelled appointment?** The
   job carries only the id and re-checks status at send time; cancelled → skipped.
10. **Why is the offer notification a separate job from promotion?** If email
   failed inside promote, the retry would find the slot already held and skip,
   so the patient would never be told. Separate job → only the email retries.

## 5 teach-back questions (answer in your own words)
1. Why does a 5-minute hold expire correctly even if the worker is switched off?
2. Walk through what happens, job by job, when a waitlisted patient ignores an offer.
3. What does "at-least-once" mean, and name two places in MediSlot that make a second run harmless.
4. What is a stalled job, and how did the crash test prove recovery?
5. Why do we queue jobs after COMMIT, and what would a transactional outbox add?
