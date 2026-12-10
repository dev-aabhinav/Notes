# `apps/web/src/components/Layout.tsx`

## Purpose
The frame around every page: **"Demo only – not for real medical bookings."**
banner (required by the brief on every page), header with links for the
user's role, the page (`<Outlet />`), footer with API status.

## Details
- `NAV[role]`: links per role; guests see search and the Lab.
- `NavLink` gives `isActive` for highlighting; `end` on `/doctor` and `/admin`
  so "My day" isn't highlighted on `/doctor/leave` (prefix match otherwise).
- Phones: links fold behind a **Menu** button (`aria-expanded`,
  `aria-controls`); `md:` classes show them inline from 768 px. Clicking a link closes the menu.
- Log out → `logout()` then `navigate('/')`.
- The banner is `role="note"` (changed from M0's `role="alert"`, which would
  make screen readers interrupt on every page load).
