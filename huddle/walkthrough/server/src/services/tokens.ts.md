# `server/src/services/tokens.ts`: access tokens and refresh-token rotation

## What this file is for

All token logic: signing/verifying the short-lived **access token** (JWT) and issuing, rotating
and revoking the long-lived **refresh token**. This is the heart of "staying logged in safely".

**Hostel analogy.**
- **Access token = your hostel ID card**, stamped by the office and valid for 15 minutes. The gate
  guard checks the stamp and the expiry time; he does not phone the office (no database lookup).
- **Refresh token = the renewal slip** kept in a sealed envelope (httpOnly cookie) that only the
  office opens. Each time you renew your ID card, the office tears up your slip and gives you a
  new one (rotation). If someone shows up with a slip that was already torn up, someone has copied
  it: the office cancels every slip in that chain and everyone must come in person again (log in).
- **Grace window:** if two of your roommates go to the office with your slip at almost the same
  moment (two browser tabs), the clerk doesn't call the police; within 10 seconds that's normal.

## Concepts first used here

### JWT (JSON Web Token)
Three base64url parts: `header.payload.signature`.
- header `{"alg":"HS256","typ":"JWT"}`,
- payload (claims) `{"sub":"<userId>","iat":...,"exp":...,"iss":"huddle","aud":"huddle-api"}`,
- signature = HMAC-SHA256(secret, header + "." + payload).

Anyone can **read** the payload (base64 is encoding, not encryption), so never put secrets in it.
Nobody can **change** it without the secret, because the signature would no longer match. That's what
makes it verifiable by any server instance without a database.

Standard claims: `sub` (subject, our user id), `iat` (issued at), `exp` (expiry), `iss` (issuer:
who made it), `aud` (audience: who it's for). Checking `iss`/`aud` stops a token minted for some
other system with the same secret from being accepted here.

### Stateless vs stateful tokens
Access token = **stateless** (self-contained, verified by math). Refresh token = **stateful** (a
random string that means something only because the DB has a row for it), which is why it can be
revoked instantly. We combine both: fast checks on every request, revocation where it matters.

### Token family
All refresh tokens descended from one login share a random `family` id. Revoking a family =
logging out that one login session on that device chain, not the user's other devices.

## Block by block

```ts
export const ACCESS_TOKEN_TTL_SECONDS = 15 * 60;
export const REFRESH_TOKEN_TTL_MS = 7 * 24 * 60 * 60 * 1000;
export const REFRESH_REUSE_GRACE_MS = 10_000;
```
Exported so routes (cookie `maxAge`) and tests use the same numbers. Note the units in the names (`_SECONDS`, `_MS`), a
classic source of bugs: jsonwebtoken's `expiresIn` takes seconds, cookies' `maxAge` takes ms.

### `signAccessToken(userId, secret)`
`jwt.sign({}, secret, { subject, expiresIn, issuer, audience, algorithm: 'HS256' })`: an empty
custom payload; all info goes through standard options, which set `sub`, `exp`, `iss`, `aud`, `iat`.

### `verifyAccessToken(token, secret)`
```ts
const payload = jwt.verify(token, secret, { algorithms: ['HS256'], issuer: ISSUER, audience: AUDIENCE });
```
- `jwt.verify` throws if the signature is wrong, `exp` has passed, or iss/aud don't match.
- **`algorithms: ['HS256']` is critical.** The token's header *claims* an algorithm. Old JWT
  libraries trusted it, so an attacker could send `"alg":"none"` (no signature) or switch RS256→HS256
  using the public key as the HMAC secret ("algorithm confusion"). Pinning the list means we only
  accept what we issue. Tested: `auth.login.test.ts` "alg: none".
- `typeof payload === 'string'` guard: `jwt.verify` can return a string for non-JSON payloads;
  TypeScript makes us handle it.

### `issueRefreshToken(userId, family = randomToken(16))`
Generates 256 random bits, stores **only `sha256(token)`**, returns the raw token (it goes only into
the cookie). A default parameter creates a new family for a fresh login; rotation passes the old family.

Why SHA-256 is fine here but not for passwords: passwords are low-entropy (people choose them), so
fast hashes can be brute-forced. A 256-bit random token can't be brute-forced however fast the
hash is. A fast hash also lets us **look up** the row by hash (argon2 salts every hash, so it couldn't).

### `rotateRefreshToken(rawToken)`: the state machine

| Stored row | Action |
|---|---|
| not found, or `revokedAt` set | 401 `REFRESH_INVALID` |
| `expiresAt` passed | 401 `REFRESH_EXPIRED` (the TTL index is lazy, so we check ourselves) |
| `usedAt` set, < 10 s ago | issue another token in the same family (two tabs) |
| `usedAt` set, ≥ 10 s ago | **revoke the whole family** with `updateMany`, 401 `REFRESH_REUSED` |
| unused | atomically mark used, issue a new token in the same family |

```ts
await RefreshToken.updateOne({ _id: stored._id, usedAt: null }, { $set: { usedAt: now } });
```
The filter includes `usedAt: null`, so MongoDB only updates if nobody used it in the meantime.
This is **optimistic concurrency** via a conditional update: single-document updates are atomic in
MongoDB. Whether we won or lost the race, the outcome is "the token was used within milliseconds",
so both callers get a fresh token, which is the grace-window behaviour.

*Why the family revoke on reuse?* Rotation means a token should only ever be presented once. If an
old one comes back after the real user already rotated, two parties hold copies: the real user and
a thief. The server can't tell which is which, so it ends the session for both; the real user just
logs in again, while the thief loses access.

### `revokeRefreshToken` / `revokeAllRefreshTokens`
Set `revokedAt` (not delete): keeping the row means a later replay is recognised as revoked rather
than "unknown". TTL removes it after expiry anyway.

## Edge cases and tests

| Case | Test |
|---|---|
| rotation returns a new, working token | `auth.refresh.test.ts` "rotates" |
| only hashes stored | "stores only hashes" |
| replay after window revokes family, legit token dies too | "detects reuse" |
| two parallel refreshes both succeed | "allows a just-used token within the grace window" |
| expired | "rejects an expired refresh token" |
| JWT round trip, 15-minute expiry, edited payload rejected | `tokens.test.ts` |
| expired / foreign-secret / alg:none JWT | `auth.login.test.ts` |

## What would break if we removed…

| Line | Effect |
|---|---|
| `algorithms: ['HS256']` | risk of accepting forged tokens via algorithm confusion |
| `issuer`/`audience` checks | tokens minted elsewhere with the same secret would be accepted |
| `usedAt: null` in the claim filter | a race could let a token be used twice without the claim being atomic |
| the family revoke | a stolen refresh token would work forever alongside the real user's |
| the grace window | users opening two tabs would get logged out everywhere |
| our own `expiresAt` check | tokens could work for up to ~60 s past expiry (TTL monitor delay) |

## Updated in M5: `verifyAccessTokenClaims`
The socket server needs to know **when** a token expires (to close the socket then), not just
whose it is. `verifyAccessTokenClaims` does all the same checks (signature, `HS256` only, issuer,
audience, expiry) and returns `{ userId, expiresAt }`. `verifyAccessToken` now just calls it and
returns `userId`, so REST and sockets share one verification path.

- `exp` in a JWT is **seconds** since 1970; JavaScript `Date` wants milliseconds, hence `* 1000`.
- A token without `exp` is now rejected explicitly (ours always have one; a hand-made token
  without it would otherwise never expire).

What would break if removed: the socket server couldn't schedule the expiry disconnect.
