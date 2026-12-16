# `server/src/services/users.ts`: profiles, privacy, search, avatar

## What this file is for

The business logic behind `/api/users`: view a profile (respecting privacy), edit my profile,
search users, set or remove my avatar. Created with `createUserService({ images, media, logger })`.

**Hostel analogy.** The office's residents register. Anyone can look up a resident's name and photo
on the board. A resident can mark their details "friends only", and then the clerk shows their bio
and friend list only to their friends.

## Concepts first used here

### Privacy check as one function: `canSeeDetails(owner, viewerId)`
```ts
owner._id.equals(viewerId) || owner.privacy === 'public' || owner.friends.some((id) => id.equals(viewerId))
```
Me, or public, or I'm in their friend list. `ObjectId.equals` because `===` compares object
identity, not value. One function, used by both the profile view and `friends.listOf`, so the
two can't disagree.

### Leaving fields out vs sending `null`
`...(visible ? { bio, friendCount } : {})`: spreading an empty object adds nothing. Hidden fields
**don't exist** in the response, rather than being `null`; the client gets `detailsVisible: false` to
show "This profile is private".

### `Promise.all`
`await Promise.all([loadMe(id), findVisibleUser(name)])` runs both queries **at the same time**
and waits for both. Two sequential awaits would take twice as long.

## Block by block

### `loadMe(userId)`
The access token is valid for 15 min even after account deletion (SECURITY.md), so if the user is
gone → `401 USER_NOT_FOUND`.

### `findVisibleUser(username)`
Only `emailVerified: true` users exist for other people. Otherwise someone could see (or befriend)
accounts that are just unverified sign-ups, possibly typed with another person's email.

### `relationship(me, other)`
Returns `self`, `friends`, or looks for a pending request in either direction:
`FriendRequest.findOne({ $or: [{from: me, to: other}, {from: other, to: me}] })` →
`request_sent` / `request_received` with `requestId` (so the UI's "Accept" button knows which
request to accept), or `none`.

### `getProfile`
Summary + `createdAt` + `detailsVisible` + (bio, friendCount if visible) + relationship.

### `updateMe`
`me.set(input)` then `me.save()`, so the `pre('save')` hook updates `searchTerms` and Mongoose
validators run. A duplicate username hits the unique index → error `11000` → `409 USERNAME_TAKEN`.
Checking "is the username free?" first and then saving would have a race between two people
claiming the same name; the index is the real guarantee.

### `search(viewerId, q, limit, cursor)`
```ts
User.find({ searchTerms: { $regex: `^${escapeRegex(q)}` }, emailVerified: true, _id: { $ne: viewerId },
            ...(after ? { username: { $gt: after.u } } : {}) })
  .sort({ username: 1 }).limit(limit + 1).select(SUMMARY_FIELDS).lean()
```
- Anchored, escaped prefix regex over the multikey index (see the User model walkthrough).
- Sort by username, which is unique, so the cursor `{ u: lastUsername }` is an exact position
  (no tie-breaker needed).
- `.lean()` returns plain objects instead of Mongoose documents: faster, less memory, fine for read-only.
- Not yourself, not unverified.

**Known limit:** search only matches the *start* of words ("zel" finds Zelinski, "linski" doesn't).
Full-text or "contains" search would need Atlas Search or a text index; prefix is what a
people-search box needs.

### `setAvatar` / `removeAvatar`
See `services/media.md`: upload → save → destroy old (best effort, logged). `removeAvatar` works
even without media configured (just clears the field).

## Tests (`users.test.ts`, `avatar.test.ts`)
Public vs friends-only profile (hidden fields absent, visible to friends), all four relationships,
404 for unknown and unverified users, PATCH success/409/400s/mass-assignment, search by surname and
username, excludes self and unverified, regex characters literal, 3-page pagination without
gaps, bad cursor 400.
