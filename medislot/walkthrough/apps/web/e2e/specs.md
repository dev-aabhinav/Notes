# Browser tests (`apps/web/e2e/*.spec.ts`)

12 tests, ~20 s locally. They prove the pieces work **together** in a real browser.

## `helpers.ts`
- `ACCOUNTS` (seeded fake users), `logIn(page, email)`: fills the form, waits
  until the URL leaves `/login` (works on phones where Log out is inside the menu).
- `firstFreeSlot(page)`: opens Dr Meera Iyer and clicks through days until one has a free slot.
- Locators by **role and label** (`getByRole('button', { name: 'Confirm booking' })`):
  the way users and screen readers find things, so tests also check accessibility basics.

## `patient.spec.ts`
- demo banner on every page; guest → `/appointments` redirects to login;
- **search → hold → countdown (4:xx/5:xx) → confirm → listed → cancel**;
- **two browser contexts**: patient A holds a slot → patient B sees exactly that time disabled → A lets it go → B sees it enabled;
- signup shows the password rule before sending.

## `dashboards.spec.ts`
Doctor day + weekly hours; overlapping blocks rejected; admin sees bookings,
cache card, doctors, failed jobs; admin form flags a bad email (`aria-invalid`).

## `lab.spec.ts`
100 requests × all four strategies → "Zero double bookings", 4 rows, each row
**Won = 1** and **Double bookings = 0**.

## `mobile.spec.ts` (Pixel 7)
Menu button opens the hidden nav; `/`, `/doctors`, `/appointments`, `/lab` have
**no sideways scroll** (`scrollWidth - innerWidth ≤ 1`).

## Lessons from writing them
- Wait for data before counting elements (the Lab's day buttons only exist after doctors load).
- Rate limits persist in Redis between runs; the prep script empties the e2e Redis database each run.
