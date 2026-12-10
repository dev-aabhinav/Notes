# `apps/web/src/lib/use-idempotent.ts`

## Purpose
Gives each **user action** an Idempotency-Key and decides when to reuse it.

```ts
const run = useIdempotent();
await run(`hold:${slotId}`, (key) => api('/api/bookings/holds', { …, idempotencyKey: key }));
```

*Clinic analogy:* you hand the receptionist a numbered ticket. If the phone
line drops and you call back with the **same** ticket number, she says "already
done, here's your booking" instead of booking you twice.

## Rules
- Same action name → same key, kept in a `useRef(Map)` (survives re-renders, doesn't cause them).
- **Success** or a **clear no (4xx)** → forget the key; the next click is a new action.
- **Network failure (status 0) or 5xx** → keep the key. We don't know if the
  server did it, so a retry must be recognised as the same request; the API's
  idempotency middleware replays the first answer.

## Why the action name includes ids
`hold:<slotId>`: holding a *different* slot is a different action and must
get a different key, or the server would replay the old answer.

## Interview question
*Why not one key per click?* Then a retry after a timeout is a new request and
could create a second hold/booking. *Why not one key forever?* Then a genuine
second attempt (after releasing) would just replay the first result.
