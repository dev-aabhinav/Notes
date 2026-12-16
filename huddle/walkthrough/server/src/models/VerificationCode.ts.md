# `server/src/models/VerificationCode.ts`

| Field | Why |
|---|---|
| `user`, `purpose` | unique together → at most one live code per purpose per user |
| `codeHash` | HMAC of the code (see `lib/crypto.ts`) |
| `attempts` | wrong guesses so far; max 5 |
| `expiresAt` | 10 minutes; TTL index cleans up |

```ts
export const CODE_PURPOSES = ['verify_email', 'reset_password'] as const;
export type CodePurpose = (typeof CODE_PURPOSES)[number];
```
`as const` makes the array's type `readonly ['verify_email', 'reset_password']` instead of `string[]`;
`(typeof X)[number]` then gives the union `'verify_email' | 'reset_password'`. One list feeds both the
Mongoose `enum` (runtime check) and the TypeScript type (compile-time check).

**TTL caveat** (the reason `consumeCode` checks expiry itself): the TTL monitor runs about every 60 s,
so an expired document can still exist briefly. TTL is for cleanup, never for security decisions.
