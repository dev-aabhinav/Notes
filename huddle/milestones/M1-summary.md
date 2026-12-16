# M1 summary: auth and security

## What was built and why

| Built | Why |
|---|---|
| `User`, `RefreshToken`, `VerificationCode` models with unique + TTL indexes | data for accounts, sessions, one-time codes; TTL cleans up unverified sign-ups, expired tokens and codes |
| Sign-up → 6-digit email code → verify (logs you in) | proves the person owns the email |
| Login with argon2id, identical errors and timing for unknown email vs wrong password | password safety + no account enumeration |
| 15-min JWT access token + 7-day rotating refresh token (hash stored, httpOnly cookie) | fast stateless checks + revocable sessions |
| Reuse detection with family revoke, 10 s grace window | stolen-token defence without logging out two-tab users |
| Logout, logout-all, forgot/reset/change password, delete account (re-auth) | full account lifecycle; password events end every session |
| `requireAuth` middleware, origin check on cookie endpoints | protected routes; CSRF defence in depth |
| Per-IP rate limits in 4 groups | guessing and email-flood protection |
| Zod validation on every body; error handler for Zod / bad JSON / big bodies | 400s with field errors; mass assignment and operator injection blocked |
| pino structured logs with header redaction; `EmailSender` interface (console / Brevo) | observability without leaking secrets; swappable email |
| 12 auth endpoints; 65 server tests; ADRs 0023–0024; `API.md`, `SECURITY.md` | |

CI: green on `789ace0`. A manual smoke test against the real server ran sign-up → code from the
log → verify → refresh → `/me`; logs showed only `[Redacted]` for cookies and auth headers.

## Key decisions and trade-offs

1. **Stateless access tokens (15 min):** no DB hit per request, but a token survives logout or
   deletion for up to 15 minutes. Accepted; documented in SECURITY.md.
2. **Refresh rotation + family revoke + 10 s grace (ADR 0023):** strong theft detection; the
   grace window is a small hole (replay within 10 s isn't detected) traded for not logging out
   users with two tabs.
3. **Hashes everywhere:** argon2id for passwords (low entropy), SHA-256 for refresh tokens (high
   entropy, needs lookup), HMAC for 6-digit codes (low entropy, needs a key).
4. **Atomic counters for code attempts:** `findOneAndUpdate` with `attempts < 5` in the filter, so
   parallel guessing can't bypass the limit (tested with 20 parallel requests).
5. **Enumeration resistance** everywhere except signup's `EMAIL_TAKEN` (usability trade-off, rate-limited).
6. **Validation inside handlers (`schema.parse`)** rather than a separate middleware, so parsed
   input is fully typed (ADR 0015 updated).
7. **Rate limits per IP in memory:** simple; moves to Redis in M7. No per-account lockout (would let anyone lock out a victim).

## How to run it

```bash
docker compose up -d --wait mongo redis
```

```bash
cp server/.env.example server/.env && npm run dev:server
```

Sign up with curl, then copy the code from the server log:

```bash
curl -s -XPOST localhost:4000/api/auth/signup -H 'content-type: application/json' -d '{"name":"Me","username":"me_1","email":"me@example.test","password":"a long password"}'
```

Tests (65 server + 2 client):

```bash
npm test
```

## 10 interview questions (with model answers)

**1. Why both an access token and a refresh token?**
The access token is a short-lived JWT any server verifies with a signature check, with no database
lookup. Short life limits damage if stolen. The refresh token is long-lived but stored server-side (as
a hash), so it can be revoked; it's only sent to `/api/auth`. Together: fast checks on every request
and real logout/revocation.

**2. What is refresh-token rotation and reuse detection?**
Every refresh returns a new refresh token and marks the old one used. A token should therefore be
seen exactly once. If an old one shows up again later, two parties hold copies, so I revoke the whole
family from that login. The thief loses access; the real user logs in again.

**3. What's the 10-second grace window for?**
Two tabs loading at once send the same refresh cookie. The second would look like a replay and log
the user out everywhere. Within 10 s of first use I issue another token instead. The trade-off is that a
replay inside that window isn't detected.

**4. Where are tokens stored on the client and why?**
Access token in memory (not localStorage, which XSS can read); refresh token in an httpOnly,
SameSite=Lax cookie with Path=/api/auth (Secure in production). XSS can't read it, CSRF is blocked
by SameSite plus an Origin check, and it only travels to auth endpoints.

**5. Why argon2id, and why not hash refresh tokens with argon2 too?**
Passwords are low-entropy, so a memory-hard slow hash makes offline guessing expensive. Refresh tokens
are 256 random bits, impossible to brute-force anyway, and I need to look them up by hash, so a
fast deterministic SHA-256 is right. argon2's random salt would make lookup impossible.

**6. How do you prevent brute-forcing a 6-digit code?**
10-minute expiry, 5 attempts per code, per-IP limit on code endpoints, single use. The attempt
count is incremented atomically in the same `findOneAndUpdate` that checks `attempts < 5`, so
parallel guesses can't race past it. Codes are stored as HMACs, so a DB leak doesn't reveal them.

**7. How do you avoid account enumeration?**
Login returns the same 401 body for unknown email and wrong password, and runs a dummy argon2
verify for unknown emails so timing matches. Resend/forgot always return 202. Verify returns
INVALID_CODE for unknown emails. Signup's 409 EMAIL_TAKEN is a conscious exception, rate-limited.

**8. What does pinning `algorithms: ['HS256']` protect against?**
The JWT header declares its own algorithm. Trusting it allowed `alg: none` (unsigned tokens) and
RS/HS confusion attacks. Pinning means only tokens signed the way I sign them are accepted. I have
a test that sends an `alg: none` token and expects 401.

**9. How does validation protect against NoSQL injection and mass assignment?**
Every body is parsed by a Zod schema: fields must be strings (so `{ "$ne": null }` objects are
rejected before reaching MongoDB) and unknown keys are stripped (so `emailVerified: true` in a
signup body is ignored). Both are tested.

**10. What happens to sessions when a password is reset or changed?**
All refresh tokens for the user are revoked, because people reset passwords when they suspect someone
else has access. Change-password then issues a fresh session for the current device. Access tokens
already issued remain valid up to 15 minutes (documented limitation).

## 5 teach-back questions for you (answer in chat)

1. Walk through `POST /api/auth/refresh` when two browser tabs send the **same** cookie at the same
   instant. What does each request see in the database, and why do both succeed?
2. Why is the refresh token hashed with SHA-256 but the email code with HMAC? What exactly could an
   attacker do with a leaked `verificationcodes` collection if we'd used plain SHA-256?
3. An attacker sends 100 wrong codes in parallel. Explain, line by line in `consumeCode`, why
   `attempts` still stops at 5. What would the naive version look like and why does it fail?
4. Why does change-password return **400** for a wrong current password, not 401? Describe what the
   frontend would do (in M4) if it were 401.
5. A user deletes their account. For the next 15 minutes their old access token is still valid.
   What happens if it's used on `/api/auth/me`, and why didn't we make every request check the DB?
