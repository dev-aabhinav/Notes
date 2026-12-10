# `apps/api/src/jobs/queues.ts`

## Purpose
Single source of truth for **queue names, job names + payload types, default
retry options and job ids**. Imported by the API (adds jobs) and the worker
(runs them), so they can't disagree on a spelling.

*Clinic analogy:* the five to-do lists on the reception wall: `holds`,
`notifications`, `waitlist`, `maintenance`, plus `system` (ping).

## Key ideas
- **`JobPayloads`**: a type mapping queue → job name → payload. Every payload
  carries **ids only** (`{ holdId }`, `{ appointmentId, kind }`). The handler
  re-reads Postgres when it runs, because state may have changed (a cancelled
  appointment must not get a reminder). Copying data into the job would act on stale data.
- **`DEFAULT_JOB_OPTIONS`**:
  - `attempts: 5`: temporary failures (provider down for a minute) usually pass.
  - `backoff: exponential, 1000 ms` → waits 1 s, 2 s, 4 s, 8 s. *Why grow?*
    A struggling service shouldn't be hammered while it recovers.
  - `removeOnComplete: 1 day / 1000 jobs`: Redis is memory; don't keep history forever.
  - `removeOnFail: 14 days`: failed jobs are the **dead-letter list** an admin reviews.
- **`jobIds`**: deterministic custom ids like `reminder_1h-<appointmentId>`.
  BullMQ ignores an `add` whose id already exists → scheduling is idempotent:
  queueing the same reminder twice (booking + hourly reconcile) creates one job.
  BullMQ forbids `:` in custom ids, hence `-`.
- **`REMINDER_LEAD_MS`**: 24 h and 1 h.

## What would break
- Payload with copied data (e.g. `startsAt`): a rescheduled appointment's old
  reminder would fire with the wrong time.
- Random job ids: every reconcile run would queue duplicate reminders.
