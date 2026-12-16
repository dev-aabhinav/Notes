# `server/src/models/RefreshToken.ts`

One document per refresh token issued (until it expires).

| Field | Why |
|---|---|
| `tokenHash` (unique) | SHA-256 of the raw token; lookup key. The raw token is never stored |
| `user` (indexed) | logout-all = `updateMany({ user })` uses this index |
| `family` (indexed) | all tokens from one login; reuse revokes the family |
| `expiresAt` | 7 days; TTL index deletes the row afterwards |
| `usedAt` | set when rotated; presenting it again = reuse (or the 10 s grace) |
| `revokedAt` | set on logout/password change/family revoke |

`ref: 'User'` lets Mongoose `populate` the user if ever needed; it does **not** create a foreign
key (MongoDB has none), so deleting a user must delete their tokens explicitly (done in `deleteAccount`).

**Hostel analogy:** the office's ledger of renewal slips, recording only each slip's fingerprint,
which chain it belongs to, and whether it was used or cancelled.
