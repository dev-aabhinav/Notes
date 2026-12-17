# `server/src/services/auth.ts`: account and session rules

## What this file is for

Every account operation: sign up, verify, log in, refresh, log out, forgot/reset/change password,
me, delete. It contains the **rules** and knows nothing about HTTP (no `req`, `res`, cookies, status
codes except through `AppError`). `routes/auth.ts` is the thin HTTP wrapper around it.

**Hostel analogy.** This is the office's rulebook clerk. The front counter (routes) takes your
form and hands back the reply envelope; the clerk in the back decides what's allowed. If tomorrow
the hostel adds a phone line (Socket.IO), the same clerk answers.

## Concepts first used here

### Service layer / separation of concerns
Route = HTTP translation; service = business rules; model = data shape. Benefits: rules are
testable without HTTP, reusable from sockets, and each file has one reason to change.

### Factory function with closure
`createAuthService({ env, email })` returns an object of functions. Each inner function "closes
over" `env` and `email` (a **closure**: a function remembers variables from the scope it was created
in). No global state, and tests can build a service with a fake email sender.

### Account enumeration
Learning *which emails have accounts* helps attackers (phishing, credential stuffing). Several
functions deliberately give identical answers for "no such account" and other failures.

## Block by block

```ts
const INVALID_CREDENTIALS = () => unauthorized('INVALID_CREDENTIALS', 'Email or password is incorrect');
const INVALID_CODE = () => badRequest('INVALID_CODE', 'The code is wrong or has expired');
```
Functions, not constants: each `throw` gets a fresh `Error` with its own stack trace.

`sendEmail` wraps the sender: provider failures become `502 EMAIL_SEND_FAILED` ("an upstream
service failed") instead of a generic 500, and the provider's error text never reaches the client.

`startSession(user)` = public user + new access token + new refresh token (new family).

`loadUser` / `loadUserWithPassword`: a valid access token can belong to a deleted account (tokens
live 15 min), so a missing user → `401 USER_NOT_FOUND`, which makes the client log out.

### `signup`
1. `byEmail?.emailVerified` → `409 EMAIL_TAKEN`. (`?.` = optional chaining: `undefined` if `byEmail` is null.)
2. Username taken by a **different** account → `409 USERNAME_TAKEN`. `_id.equals()` compares ObjectIds by value;
   `===` would compare object identity and always be false.
3. Hash the password *after* the cheap checks, so we don't spend argon2 time on doomed requests.
4. Pending account with the same email → overwrite it (`byEmail.set(fields).save()`); else create.
5. Race: two sign-ups with the same email at the same instant both pass step 1, and the **unique index**
   rejects the second insert with error code 11000 → `409 ACCOUNT_EXISTS`. *The database is the
   final guard for uniqueness; app-level checks only give nicer messages.*
6. Issue a code and email it.

### `verifyEmail`
Unknown email, already verified, wrong code: all `INVALID_CODE`. On success:
`user.unverifiedExpiresAt = undefined` makes Mongoose `$unset` the field, so the TTL index stops
applying and the account is permanent. Returns a session: verifying logs you in.

### `resendVerification` / `forgotPassword`
Return silently when there's nothing to do; the route always answers 202. Forgot-password only for
**verified** accounts (an unverified account's "password" was never proven to belong to the email owner).

### `login`
- `.select('+passwordHash')` explicitly requests the hidden field.
- Unknown email → verify against the dummy hash (timing) → `INVALID_CREDENTIALS`.
- Wrong password → the same error.
- Unverified → `403 EMAIL_NOT_VERIFIED`, **checked after the password**, so it only tells the real
  owner something.

### `refresh`
Delegates rotation to `tokens.ts`, reloads the user (they may have been deleted), signs a new access token.

### `resetPassword`
Consumes a `reset_password` code (a `verify_email` code can't be used: different `purpose`), sets the new
hash, `passwordChangedAt`, and **revokes all refresh tokens**. People reset because they fear
someone else has access, so every session must end.

### `changePassword`
Requires the current password. Wrong → `400 WRONG_PASSWORD` (a 401 would trigger the client's
"token expired → refresh" logic). Revokes all sessions, then starts a new one for this device.

### `deleteAccount`
Requires the password again (**re-authentication** for destructive actions: a stolen access token alone
can't delete the account). Deletes dependent data first, the user last, so a crash halfway leaves a
retryable state. M2–M6 will add posts, friendships, chats and media to this cleanup.

## Tests

`auth.signup.test.ts`, `auth.login.test.ts`, `auth.refresh.test.ts`, `auth.password.test.ts`
cover every function, including enumeration-safe answers, race on parallel code guesses, and
session revocation after reset/change/delete.

## What would break if we…

| Change | Effect |
|---|---|
| returned different errors for unknown email vs wrong password | attackers could list accounts |
| skipped `revokeAllRefreshTokens` on reset | an attacker already logged in would stay logged in |
| relied only on `findOne` checks for uniqueness | a race creates two accounts with one email (prevented by the unique index) |
| deleted the user first in `deleteAccount` | a crash would leave orphan sessions |

---

## Updated in M2

### New dependencies: `images`, `media`, `logger`
`toPublicUser(user, images)` now needs `images` to turn `avatarPublicId` into URLs; the account
response now includes `bio`, `privacy`, `avatar`, `friendCount`.

### `deleteAccount` cleans up more
```ts
await User.updateMany({ friends: user._id }, { $pull: { friends: user._id } });
await FriendRequest.deleteMany({ $or: [{ from: user._id }, { to: user._id }] });
if (user.avatarPublicId && media) await media.destroy(...).catch(log a warning);
await User.deleteOne({ _id: user._id });
```
- `updateMany({ friends: id })` uses the `{ friends: 1 }` multikey index to find everyone who
  lists this user, and `$pull`s the id from each.
- **Dependent data first, user last**: if anything fails halfway, the account still exists and
  the user can retry. The other order would leave friends pointing at a missing account.
- The Cloudinary delete is **best effort**: an outside service being down must not stop someone
  deleting their account. The orphaned image id is logged.

---

## Updated in M3
`deleteAccount` calls `deleteUserContent(user._id, media, logger)` (see `services/cleanup.ts.md`)
before the friend cleanup and before deleting the user, keeping the "dependents first, user last"
order.

## Updated in M5: closing sockets when sessions end
- New dependency: `hub`.
- **`endAllSessions(userId)`** = revoke every refresh token **and** `hub.disconnectUser(userId)`.
  Used by log-out-everywhere, password reset and password change. Without the socket step, an
  open tab elsewhere would keep receiving chat messages for up to 15 minutes (until its access
  token expired), even though the user just said "log everyone out".
- After a password change, this tab's socket closes too; the web app has a new access token from
  the change-password response, so it reconnects straight away.
- **`deleteAccount`** ends with `hub.disconnectUser`, after the cleanup.

What would break if removed: "log out everywhere" would leave live sockets running.
