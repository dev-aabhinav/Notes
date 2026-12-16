# `server/src/services/codes.ts`: one-time email codes

## What this file is for

Issues and checks the 6-digit codes used for email verification and password reset (ADR 0024).

**Hostel analogy.** The office writes a 6-digit number on a slip and posts it to your room (your
inbox). To prove you live in that room, you read it back at the counter. The office doesn't keep
the number itself, only a fingerprint of it made with a secret stamp, so a burglar who steals the office's
file learns nothing. You get 5 tries, then the slip is void. Each slip works once and expires in 10 minutes.

## Concepts first used here

### Upsert
"Update if it exists, insert if not" (`{ upsert: true }`). Together with the unique index on
`(user, purpose)` it guarantees at most one live code per purpose; a new request overwrites the old.

### Atomic conditional update (`findOneAndUpdate`)
MongoDB applies one document update completely and in isolation. A filter on the update itself
("only if attempts < 5") means the check and the increment happen as **one** step; no other request
can sneak in between.

## Block by block

### `issueCode(userId, purpose, secret)`
```ts
const code = randomDigits(6);
await VerificationCode.updateOne({ user: userId, purpose },
  { $set: { codeHash: hmacSha256(secret, code), attempts: 0, expiresAt: new Date(Date.now() + CODE_TTL_MS) } },
  { upsert: true });
return code;
```
Returns the plain code only so the caller can email it; it is never stored or logged in production.

### `consumeCode(userId, purpose, code, secret)`
```ts
const stored = await VerificationCode.findOneAndUpdate(
  { user: userId, purpose, attempts: { $lt: MAX_CODE_ATTEMPTS }, expiresAt: { $gt: new Date() } },
  { $inc: { attempts: 1 } },
  { returnDocument: 'after' },
);
```
1. Find the live code **and** count this attempt in one atomic step. If attempts are used up or the
   code is expired, the filter matches nothing → `null` → return `false`.
2. Compare HMACs with `safeEqual` (constant time).
3. On success, `deleteOne`. If two requests with the correct code race, only one gets
   `deletedCount === 1`; the other returns `false`. **Single use guaranteed.**

**The bug this design avoids:** the naive version reads the document, checks `attempts < 5`,
compares, then increments. Fire 100 guesses at once and all 100 read `attempts = 0` before any
increment lands, so the limit is bypassed. Our test sends 20 parallel wrong guesses and asserts
`attempts` ends at exactly 5.

`returnDocument: 'after'`: Mongoose 9's name for "give me the document after the update" (the old
`new: true` option is deprecated).

## Tests (`auth.signup.test.ts`, `auth.password.test.ts`)

| Case | Covered |
|---|---|
| 5 wrong tries kill the code, even the right one fails after | yes |
| 20 parallel wrong guesses → attempts = 5 | yes |
| expired code rejected | yes (expiry set in the past directly in the DB) |
| new sign-up replaces the old code | yes |
| verify_email code refused on reset-password | yes |
| code is single use | yes (`countDocuments` = 0 after verify) |

## What would break if we removed…

| Part | Effect |
|---|---|
| `attempts: { $lt: 5 }` in the filter | unlimited guesses: 1,000,000 codes can be brute-forced |
| `expiresAt: { $gt: now }` | codes valid until the TTL monitor happens to delete them |
| the HMAC (store plain code) | a DB read leaks working codes |
| `deleteOne` + `deletedCount` check | a code could be used twice |
