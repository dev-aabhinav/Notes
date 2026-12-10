# `apps/api/src/routes/auth.ts`

## Purpose
`POST /signup`, `POST /login`, `POST /logout`, `GET /me` under `/api/auth`.

## Cookie options (the security core)
| Option | Meaning | Protects against |
|---|---|---|
| `httpOnly: true` | JavaScript can't read the cookie | XSS stealing the session |
| `secure` (prod) | Only sent over HTTPS | Network sniffing |
| `sameSite: 'lax'` | Not sent on cross-site POSTs | Most CSRF (a malicious site submitting a form to us) |
| `maxAge` 7 days | Matches the Redis TTL | Stale cookies |

**CSRF** = Cross-Site Request Forgery: another site makes your browser send a
request to ours with your cookie. SameSite=Lax blocks the cookie on those, and
our API only accepts JSON bodies, which a plain cross-site HTML form can't send.

## Signup
1. `parseInput(signupRequestSchema, req.body)`: the schema has no `role`, so
   `"role":"clinic_admin"` is dropped. Signup **always** creates a patient
   (prevents privilege escalation).
2. Hash the password, `INSERT … RETURNING *`.
3. Duplicate email → Postgres error `23505` → 409 `EMAIL_TAKEN`. We let the
   UNIQUE constraint decide instead of "SELECT first, then INSERT", because two
   simultaneous signups could both pass the SELECT (**check-then-act race**).
   Same idea as double booking, in miniature. Tested with 3 parallel signups → one 201.
4. Start a session, return 201 + public user.
   (Trade-off: 409 reveals that an email is registered. Most sites accept this
   for signup; login does not reveal it.)

## Login
1. Validate, look up user by (lower-cased) email.
2. **Always** run one scrypt verify, against the dummy hash if no user, so timing doesn't leak.
3. Wrong email or password → identical 401 `INVALID_CREDENTIALS`.
4. `startSession` destroys any session cookie the browser already had, then creates
   a new one: **session rotation** prevents *session fixation* (attacker plants a
   known token, waits for you to log in with it).

## Logout
Destroy the Redis key (instant revocation), `clearCookie` with the same options
(minus maxAge) so the browser matches and deletes it. Always 204.

## Tests (`auth.test.ts`, 13 tests)
Signup creates patient + session, no hash in response; cookie HttpOnly +
SameSite=Lax; role ignored; duplicate any-case → 409; parallel signups → one
account; 400 details; login ok (mixed-case email); wrong password and unknown
email give identical bodies; rotation kills old token; /me 401 without/with fake
cookie; logout kills cookie; deleted user → 401.

## M5: rate limits
`POST /signup` → per IP (10/h). `POST /login` → per IP (20/15 min) **and** per
email (10/15 min), lower-cased and trimmed so `Victim@Example.com ` counts as
the same account. Two keys because attacks come two ways: one machine trying
many accounts, or many machines guessing one account.
