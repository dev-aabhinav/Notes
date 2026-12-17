# `server/src/models/Call.ts`: one document per call

## What this file is for
Defines how a call is stored. The same document serves two purposes: while a call is
**active** (`ringing` or `ongoing`) it is the live state the server checks on every step; once it
is **final** (`ended`, `missed`, `declined`, `busy`) it is a row in the call history.

```mermaid
stateDiagram-v2
    [*] --> ringing: invite
    [*] --> busy: callee already on a live call
    [*] --> missed: callee offline
    ringing --> ongoing: callee accepts
    ringing --> declined: callee declines
    ringing --> missed: caller cancels / 30 s / caller's tab gone
    ongoing --> ended: hang up / a tab disconnects
```

## Concepts first used here

### `as const` arrays as the single list of allowed values
`CALL_KINDS = ['audio', 'video'] as const` makes TypeScript treat the array as the exact tuple
`readonly ['audio', 'video']`, so `(typeof CALL_KINDS)[number]` is the type `'audio' | 'video'`.
One list feeds three places: the Mongoose `enum`, the Zod schema (`z.enum(CALL_KINDS)`), and the
TypeScript type. Add a value once and all three agree.

### Active vs final statuses
`ACTIVE_CALL_STATUSES = ['ringing', 'ongoing']`. Everything that asks "is this person on a call?"
or "which call is this socket in?" only looks at these. Final calls are never changed again.

### `participants` next to `caller` and `callee`
To list "my calls" you would need `caller = me OR callee = me`, which needs two index scans
merged. Storing `participants: [caller, callee]` makes it one **multikey index** (an index over
an array has one entry per element), so `{ participants: me }` finds every call I was in, sorted
by `createdAt`. A little duplication for a simpler, faster query (same idea as `members.user` on
chats).

### Socket ids in the database
`callerSocket` is the tab that pressed "call"; `calleeSocket` is the tab that pressed Accept
(`null` until then). Socket.IO gives every connection a random id. Storing them makes "this
exact tab is in the call" a fact the whole system can see, including another API instance in M7.
They never leave the server (`viewOf` in the service doesn't include them).

### Partial indexes
`partialFilterExpression: { status: { $in: ['ringing', 'ongoing'] } }` puts only active calls in
the index. Almost every call document is finished history, so these indexes stay tiny, and the
queries that use them (busy check, signal relay, disconnect cleanup) always include that status
filter, which is what lets MongoDB use a partial index. Hostel analogy: the warden's board lists
only rooms with a call in progress, not every call ever made.

### `timestamps: { createdAt: true, updatedAt: false }`
`createdAt` is when it started ringing (used for history order and the stale-ringing check).
`updatedAt` would change on every transition and nothing reads it.

## Block by block
- **`CALL_KINDS`, `CALL_STATUSES`, `ACTIVE_CALL_STATUSES`**: the allowed values (above). The
  comment draws the state machine so the file explains itself.
- **Schema fields**: `caller`, `callee`, `participants`, `kind`, `status`, `callerSocket`,
  `calleeSocket`, `answeredAt` (for the duration: `endedAt − answeredAt`), `endedAt`.
- **Index 1** `{ participants, createdAt: -1, _id: -1 }`: history newest first, with `_id` as the
  tie-breaker for the cursor (same pattern as posts and notifications).
- **Index 2** partial `{ participants, status }`: "does this user have an active call?"
- **Indexes 3 and 4** partial `{ callerSocket }`, `{ calleeSocket }`: "which active call is this
  socket in?" (signal relay and disconnect).
- **`CallDoc`**: the type of a loaded document, used by the service.

## What would break if removed
- `participants`: history would need an `$or` over two fields, and account deletion would too.
- The socket fields: signals could only be routed to users (every tab gets the offer), and a
  closed tab couldn't be matched to its call.
- `answeredAt`: no call duration in the history.
- The partial filters: the indexes would grow with all history (they would still work, just bigger).
- Index 1: listing calls would scan and sort in memory.
