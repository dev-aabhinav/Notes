# `apps/api/src/notifications/sms.ts` (see also email.ts)

## Purpose
Hide **which provider** sends messages behind tiny interfaces:
`EmailSender.send({to, subject, text})`, `SmsSender.send({to, text})`.
The notifier only knows the interface (dependency inversion), so swapping
providers or using fakes in tests needs no other change.

## Email senders
- **`createMailpitSender(baseUrl, from)`**: POSTs JSON to Mailpit's HTTP API
  `/api/v1/send`. Mailpit is a free **test inbox** in docker-compose: catches
  every email, delivers none; view at `http://localhost:8025`. HTTP instead of
  SMTP → no library (built-in `fetch`). `AbortSignal.timeout(10s)`: a hung
  provider fails the attempt (→ retry) instead of blocking the worker forever.
  Non-2xx → throw → job retried.
- **`createConsoleEmailSender`**: no `MAILPIT_URL` → just print.
- **`createMemoryEmailSender({failFirst})`**: tests; can fail the first N
  sends to prove retries; counts `attempts`.

## SMS
- **`createMockSmsSender`**: records + prints, sends nothing. Real SMS costs
  per message and the brief says mock unless approved (ADR 0017). Logs **mask**
  the number (`+910****00`): logs often go to third-party services.

## What would break
- No timeout on fetch: one hung provider call holds a worker slot forever;
  with concurrency 10, ten hangs stop all notifications.
