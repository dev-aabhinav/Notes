# `server/src/models/FriendRequest.ts`: pending friend requests

## What this file is for

The Mongoose model for a friend request: `from`, `to`, `createdAt`. A document exists **only while
the request is pending** (ADR 0025).

**Hostel analogy.** A request slip pinned on the notice board. When B accepts, the office writes
both names in each other's register (the `friends` arrays) and **takes the slip down**. Reject or
cancel also takes the slip down. The board never fills up with old slips.

## Concepts first used here

### `ref: 'User'`
Tells Mongoose which model this ObjectId points to, so `.populate('from')` can replace the id with
the user document (a second query that Mongoose runs for you). It is **not** a foreign key: MongoDB
doesn't stop you deleting the user. That's why the service filters out requests whose user is gone,
and account deletion deletes requests in both directions.

### `timestamps: { createdAt: true, updatedAt: false }`
Requests are never edited, so only `createdAt` is kept.

### Compound unique index `{ from: 1, to: 1 }`
At most one request A→B. The **database** enforces it, so even two identical requests sent in the
same millisecond can't both succeed: the second insert fails with error code `11000` (duplicate
key), which the service turns into `409 REQUEST_EXISTS`. A→B and B→A are different keys; the
service handles that case by auto-accepting.

### Indexes `{ to: 1, createdAt: -1 }` and `{ from: 1, createdAt: -1 }`
"My incoming requests, newest first" and "my outgoing requests, newest first". With the sort field
in the index, MongoDB reads them already in order, no in-memory sort.

## Why not keep a `status` field?
I first planned `status: pending | accepted | rejected`. Rejected (ADR 0025): the history is never
shown, and with a unique `{from, to}` index you couldn't send a new request after a rejection unless
the index were made partial. Deleting is simpler.

## Tests (`friends.test.ts`)
Three simultaneous identical requests → exactly one 201 and one document; requests deleted on
accept/reject/cancel/auto-accept and on account deletion.
