# `server/src/services/friends.ts`: friend requests, friend lists, suggestions

## What this file is for

Everything behind `/api/friends` and `GET /api/users/:username/friends`: send, accept, reject,
cancel, unfriend, list friends (mine or someone else's, respecting privacy), list incoming/outgoing
requests, and "people you may know".

**Hostel analogy.** Request slips on the notice board (`FriendRequest`), and each resident's own
register of friends (the `friends` array). Becoming friends = write each name in the other's
register and take the slip down.

## Concepts first used here

### `bulkWrite`
Sends several write operations to MongoDB in **one round trip**. Here: two `updateOne`s, one per
user. Not a transaction: each update is atomic on its own document, but the pair is not.

### `$addToSet` and `$pull`
- `$addToSet: { friends: b }` adds `b` only if it isn't there already.
- `$pull: { friends: b }` removes every `b`.
Both are **idempotent**: doing them twice gives the same result as once. That's what makes the
missing transaction acceptable: if the server died between the two updates, repeating the action
repairs the one-sided friendship (ADR 0025).

### Why no transaction?
MongoDB transactions need a replica set (more setup locally and in CI), add latency, and here the
worst case is a harmless one-sided friendship that retry fixes. For money, use a transaction.

### Aggregation pipeline
A list of stages that documents flow through inside MongoDB, like an assembly line. Used for
suggestions:

```mermaid
flowchart LR
  A["$match: my friends' documents"] --> B["$unwind: one doc per (friend, friend-of-friend)"]
  B --> C["$match: drop me, my friends, pending"]
  C --> D["$group by person: count = mutual friends"]
  D --> E["$sort: most mutual first, _id tiebreak"]
  E --> F["$limit 10"]
```
Example: my friends F1, F2. F1's friends: X, Y. F2's friends: X. After `$unwind`: (F1,X), (F1,Y),
(F2,X). `$group` by the second value: X → 2, Y → 1. So X is suggested first with 2 mutual friends.

### `populate`
`FriendRequest.find(...).populate('from', SUMMARY_FIELDS)` replaces each `from` id with that
user's name/username/avatar (Mongoose runs one extra `find` with `$in` for all of them).

## Block by block

### `makeFriends(a, b)`
`bulkWrite` with two `$addToSet`, then delete pending requests **in both directions**.

### `assertBelowFriendLimit(...users)`
`409 FRIEND_LIMIT` if either side already has 1,000. (Two accepts racing at 999 could reach 1,001.
That's harmless for a soft cap; a hard cap would need a conditional update like
`{ 'friends.999': { $exists: false } }`.)

### `friendsPage(owner, limit, cursor)`
`User.find({ _id: { $in: owner.friends }, username > cursor })`, sorted by username, limit+1,
summary fields only.

### `listMine` / `listOf`
`listOf` checks `canSeeDetails` first: friends-only users' lists → `403 PROFILE_PRIVATE`.

### `incoming` / `outgoing`
Newest first, capped at 100 (pending requests are naturally few, so no pagination). `.filter((r) => r.from)`
drops requests whose sender was deleted a moment ago (populate gives `null`).

### `send(userId, username)`: order of checks
1. load both (in parallel); 2. self → `400 CANNOT_FRIEND_SELF`; 3. already friends → `409`;
4. limit; 5. **reverse request exists?** → become friends now, return `{ status: 'friends' }`;
6. create the request; duplicate key `11000` → `409 REQUEST_EXISTS`.

Step 5: if B already asked A and A now asks B, both clearly want it. Without it, there'd be two
crossing requests and the UI would be confusing.

### `accept(userId, requestId)`
`findOne({ _id: requestId, to: userId })`: the `to: userId` in the filter is the **authorization
check**. Someone else's request simply isn't found → `404`, never `403`, so request ids reveal
nothing. If the sender was deleted meanwhile, the stale request is removed and `404 USER_NOT_FOUND`.

### `reject` / `cancel`
`findOneAndDelete` with `to: userId` (reject) or `from: userId` (cancel): check and delete in one
atomic step.

### `unfriend`
Two `$pull`s. Unfriending a non-friend is a no-op that still returns 204 (idempotent DELETE).

### `suggestions(userId, limit = 10)`
1. Build `excluded`: me, my friends, everyone with a pending request either way.
2. The pipeline above.
3. Load those users (verified only), keep the ranked order with a `Map`.
4. If fewer than 10, fill with the newest verified users not excluded (`mutualCount: 0`), so a new
   user with no friends still sees people.

## Tests (`friends.test.ts`)
Full send → lists → accept flow; auto-accept; duplicates/self/unknown/already friends; 3 parallel
identical sends → one request; only recipient can accept/reject and only sender can cancel; bad id
400; friend limit; pagination sorted by username; private list 403; unfriend both sides and
idempotent; suggestions ranked 2-mutual then 1-mutual, excluding me, friends and pending; fill for
a loner; account deletion cleanup.

## Updated in M5: live updates and notifications
- New dependencies: `hub` and `notifications` (injected, like everything else).
- **`friendsChanged(...ids)`** sends `friends:changed` (no payload) to both people after every
  change: send, accept (including the auto-accept when both asked each other), reject, cancel,
  unfriend. The web app refetches friend lists and request badges when it hears it. This
  replaced the 60-second polling from M4: updates are instant and idle tabs make no requests.
  The event carries no data on purpose: the client already knows how to load the lists, and a
  payload would duplicate that logic.
- **Notifications**: `friend_request` to the receiver when a request is sent; `friend_accepted`
  to the original sender when accepted. In the auto-accept case (they had asked me first), the
  other person gets `friend_accepted`, because from their side their request was accepted.

What would break if removed: friend lists and badges update only on reload; no notifications for requests.
