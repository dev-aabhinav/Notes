# `apps/api/src/routes/waitlist.ts`

Patient-only router under `/api/waitlist`:

| Route | Idempotency key | Then queues |
|---|---|---|
| `POST /` join | yes | – |
| `GET /` mine | – | – |
| `POST /:id/accept` | yes | reminders (`appointmentBooked`) |
| `DELETE /:id` leave | no (DELETE) | `promote` if an offer was released |

Same shape as `bookings.ts`: validate with Zod (`parseInput`), call the
service, **then** tell the producer. The producer never throws, so a Redis
outage can't turn a successful accept into an error.

## M5
Same `booking` rate-limit budget as the bookings routes (same key name, so a
bot can't double its budget by using both). Accept and leave invalidate the slot's doctor.
