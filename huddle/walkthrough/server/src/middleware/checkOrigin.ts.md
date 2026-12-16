# `server/src/middleware/checkOrigin.ts`: second CSRF defence

## Concept: CSRF (cross-site request forgery)

**Hostel analogy.** A prankster in another hostel slips a pre-filled form into your bag; when
you walk past the office, the clerk sees *your* ID card clipped to it and processes it. Browsers
attach cookies automatically, so a page on `evil.com` can make your browser POST to our API with
your refresh cookie.

**Defences, layered:**
1. `SameSite=Lax` cookie: browsers don't attach it to cross-site POSTs at all.
2. This middleware: browsers always send an `Origin` header on cross-site POSTs, and page
   JavaScript cannot forge it. If it's present and isn't our frontend → `403 BAD_ORIGIN`.

A missing `Origin` is allowed: that's curl, server-to-server or tests, none of which can ride a
user's browser cookie. Applied only to `/refresh` and `/logout`, the endpoints that act on the cookie.
Other endpoints authenticate with the `Authorization` header, which browsers never add automatically,
so CSRF doesn't apply to them.

Tested: `auth.refresh.test.ts` "refuses requests from another origin".
