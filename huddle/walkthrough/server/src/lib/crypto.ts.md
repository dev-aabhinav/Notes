# `server/src/lib/crypto.ts`: small crypto helpers

All built on Node's `node:crypto` module, which uses the operating system's secure random source
(never `Math.random()`, which is predictable and not meant for security).

| Function | What | Why this way |
|---|---|---|
| `randomToken(bytes = 32)` | 32 random bytes → base64url string (43 chars) | 256 bits: unguessable. base64url has no `+ / =`, safe in cookies/URLs |
| `sha256(value)` | fast hash, hex | for **high-entropy** secrets (refresh tokens): brute force is impossible anyway, and a deterministic hash allows lookup by hash |
| `hmacSha256(secret, value)` | keyed hash | for **low-entropy** secrets (6-digit codes): without the key, the 1,000,000 possibilities can't be tried offline |
| `randomDigits(6)` | `crypto.randomInt(0, 10**6)` padded: `"004821"` | `randomInt` avoids **modulo bias** (`random % 1000000` makes some numbers slightly likelier); `padStart` keeps leading zeros |
| `safeEqual(a, b)` | constant-time comparison | `===` stops at the first difference, so its timing leaks how much matched; `timingSafeEqual` always checks every byte. It throws on different lengths, hence the length check first |

**Hostel analogy for HMAC:** a fingerprint made with the warden's personal stamp. Anyone can make a
plain fingerprint of each of the million possible numbers and compare; only the warden can make
stamped ones.

Tests: `tokens.test.ts` (randomDigits format, safeEqual including different lengths).
