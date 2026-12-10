# `packages/shared/src/waitlist.ts`

- `WAITLIST_OFFER_MINUTES = 15`: longer than the 5-minute hold, because the
  patient wasn't looking at the screen when the slot opened; they need time to
  see the email/SMS.
- `joinWaitlistSchema`: `{ doctorId: uuid, date: 'YYYY-MM-DD' }`; the date is the clinic-local day.
- `WaitlistStatus`, `WaitlistEntryDto` (offer is `null` unless `offered`).
Shared so the M6 UI validates and types exactly like the API.
