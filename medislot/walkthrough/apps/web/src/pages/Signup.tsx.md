# `apps/web/src/pages/Signup.tsx`

Creates a **patient** account (doctors are added by a clinic admin).
`signupRequestSchema` checks name, email and the 8+ character password in the
browser; the API checks again and answers 409 if the email is taken.
Tells users to use made-up data (demo rule: never collect real health info).
`autoComplete="new-password"` lets password managers suggest one.
