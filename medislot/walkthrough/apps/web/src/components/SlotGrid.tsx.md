# `apps/web/src/components/SlotGrid.tsx`

One day's slots as buttons in a responsive grid (3 → 4 → 6 columns).
Free = teal button; taken = grey, struck through, **disabled** (still shown,
so the patient sees "the day is full" rather than "the doctor isn't working").
Times are formatted in the timezone passed in (the clinic's).
`SlotView = { id, startsAt, endsAt, available }` matches the availability API.

*Clinic analogy:* the appointment book page for that day, with taken lines crossed out.
Reminder: `available` may be up to 30 s old (cache). The hold request decides.
