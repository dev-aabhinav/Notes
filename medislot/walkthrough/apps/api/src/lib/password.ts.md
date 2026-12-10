# `apps/api/src/lib/password.ts`

## Purpose
`hashPassword` and `verifyPassword` using **scrypt** from Node's `crypto`
(ADR 0012), plus a dummy hash for timing-safe logins.

**Clinic analogy:** we never keep a copy of your key. We keep a mould only
your key fits, and making each test key takes so long that trying millions
of keys against a stolen mould takes years.

## Concepts
- **Hash**: one-way function: easy password → hash, infeasible hash → password.
- **Salt**: random bytes mixed in per password. Same password → different
  hashes; precomputed tables useless.
- **Slow / memory-hard**: scrypt needs lots of RAM per guess, which makes GPU
  cracking farms expensive. Fast hashes (SHA-256) are wrong for passwords.

## Block by block
- `N = 2**15, r = 8, p = 1`: memory ≈ 128 × N × r = 32 MiB per hash.
  OWASP suggests 2^17; we chose 2^15 for the 512 MB free tier (ADR 0012).
- `scryptAsync`: wraps the callback API in a Promise. The callback version
  runs on **libuv's thread pool**, so the event loop keeps serving other requests.
- `maxmem`: Node refuses scrypt above 32 MiB by default; we allow 2× what's needed.
- Stored as `scrypt$32768$8$1$<salt>$<hash>`: the parameters travel with the
  hash, so N can be raised later and old hashes still verify.
- `verifyPassword`: split, check all six parts exist (malformed → `false`,
  never throw), recompute with the stored salt and params, then
  `timingSafeEqual`. A normal `===` stops at the first different byte, so
  response time leaks how many bytes matched.
- `getDummyHash()`: computed once, lazily (`??=` = assign only if undefined).
  Login verifies against it when the email doesn't exist, so "no such user"
  and "wrong password" take the same time.

## Tests (`password.test.ts`)
Right/wrong password; hash never contains the password and starts with the
expected params; same password hashed twice differs; malformed stored values → false.
