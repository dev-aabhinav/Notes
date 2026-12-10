# `apps/web/src/components/DemoResetButton.tsx` (M9)

Footer button. On mount it asks `GET /api/demo`; renders nothing unless
`resetEnabled` (off locally and in tests). Click → `window.confirm` (it deletes
everything) → `POST /api/demo/reset` with body `{}` (so it's JSON, see the
route's CSRF guard) → `window.location.assign('/')`: a full page load so every
screen and the auth state start fresh. A 429 shows "Reset recently. Try again in N min." using `Retry-After`.
Checked in a real browser: reset logs you out and lands on the home page; a second press shows the 10-minute message.
