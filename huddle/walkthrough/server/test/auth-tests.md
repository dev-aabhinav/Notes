# Auth test suites (M1)

Files: `auth.signup.test.ts`, `auth.login.test.ts`, `auth.refresh.test.ts`, `auth.password.test.ts`,
`rateLimit.test.ts`, `tokens.test.ts`, `email.test.ts`. Together with `env.test.ts` and
`health.test.ts`: **65 server tests**, all against a real MongoDB (except the pure unit tests).

## Testing techniques used (and why)

| Technique | Where | Why |
|---|---|---|
| Change the DB directly to simulate time | expired code, expired refresh token, "used long ago" | faster and deterministic vs. waiting 10 minutes or faking clocks (fake timers would also affect Mongoose internals) |
| Craft tokens by hand | expired JWT, foreign secret, `alg: none` | proves the verifier rejects attacks, not just that valid tokens work |
| `Promise.all` of parallel requests | 20 parallel wrong codes; 2 parallel refreshes | exposes race conditions that sequential tests can't |
| Compare full bodies | wrong password vs unknown email | proves the responses are *identical* (enumeration) |
| Read the outbox | every code | tests the real email path without sending email |
| Fake `fetch` | Brevo sender | tests the HTTP call shape without a network or API key |
| Low limits per test app | rate limits | each `createTestApp` has its own limiter memory, so tests don't affect each other |

## What each suite proves

- **signup:** normalisation (case/spaces), argon2id hash stored, code HMAC'd, field-level validation
  errors, mass assignment ignored, invalid JSON, `EMAIL_TAKEN`, `USERNAME_TAKEN` (case-insensitive),
  re-signup of pending accounts; verify logs in with correct cookie attributes; 5-attempt limit;
  parallel guesses capped at 5; expired code; unknown email same answer; resend behaviour.
- **login:** success (case-insensitive email), identical 401s, unverified → 403; `/me` with
  valid/missing/expired/forged/alg:none tokens.
- **refresh:** rotation, hashes only, reuse revokes the family (including the newer legit token),
  two-tab grace, expiry, missing cookie, bad origin; logout, idempotent logout, logout-all across devices.
- **password:** forgot → reset → old password fails, new works, old sessions dead; no email for
  unknown accounts; verify code can't reset; weak new password; change-password new session + old
  revoked; wrong current password → 400; delete account removes user, tokens, codes; old access
  token → `USER_NOT_FOUND`; wrong password keeps the account.
- **rate limits:** 429 after the limit with `RateLimit-Policy` header; groups are independent.
- **tokens/crypto (unit):** JWT round trip, 15-minute expiry, edited payload rejected,
  `randomDigits` format, `safeEqual`.
- **email (unit):** Brevo request shape and error without body leakage.
