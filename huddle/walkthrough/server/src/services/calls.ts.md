# `server/src/services/calls.ts`: the call state machine (signaling)

## What this file is for
Everything the server does for calls: ringing, answering, declining, hanging up, relaying the
WebRTC setup messages between exactly two tabs, cleaning up after disconnects and crashes, the
ring timeout, missed-call notifications, and the call history. The socket handlers in
`realtime/socket.ts` are thin: they validate and call these functions.

Hostel analogy: WebRTC is talking **through the windows**, room to room. This file is the
**warden**: it keeps the register of who is on a call, rings the other room, and passes the notes
the two rooms need to find each other's windows. It never carries the voices.

```mermaid
sequenceDiagram
    participant A as Caller tab
    participant S as calls service
    participant D as MongoDB
    participant B as Callee tab(s)
    A->>S: invite(calleeId, kind)
    S->>D: friends? A busy? B busy? B online?
    S->>D: create {status: ringing, callerSocket}
    S->>S: start 30 s ring timer
    S->>B: call:incoming (every tab)
    B->>S: accept(callId) from one tab
    S->>D: findOneAndUpdate {status: ringing} → ongoing, calleeSocket
    S->>A: call:accepted (calling tab only)
    S->>B: call:ended answered_elsewhere (other tabs)
    A->>S: signal(offer) ... B->>S: signal(answer) ... candidates
    S->>D: is this socket in this ongoing call?
    S-->>B: forwarded to the other socket only
```

## Concepts first used here

### Atomic state transitions (compare-and-set)
Every change is **one** `findOneAndUpdate` whose filter includes the status we expect:
`{ _id, callee: me, status: 'ringing' } → { status: 'ongoing' }`. MongoDB applies a single-document
update atomically, so if the caller cancels at the same moment, only one of the two updates
matches; the other finds nothing. This is "compare-and-set": change it only if it is still what I
think it is. No locks, no transactions, and correct across several server instances.
Hostel analogy: two people reach for the same key on the board; whoever takes it first has it,
the other finds an empty hook.

### `finish(callId, from, to, reason)`: one exit for every ending
All endings go through one function: atomic update from `from` to `to`, clear the ring timer,
tell both users (`call:ended` with the reason), and if the call became `missed`, notify the
callee. It returns `false` when another path already ended the call, so nobody is told twice.

### Routing per socket, not per user
`hub.toSocket(call.callerSocket, ...)` sends to one tab. All of the callee's tabs ring
(`toUsers`), but once one tab accepts, the offer, answer and candidates go only between the two
sockets stored in the call. `signal()` looks the call up with
`{ _id, status: 'ongoing', $or: [{ callerSocket: me }, { calleeSocket: me }] }`: if this socket
is not one of the two, nothing is found and nothing is sent.

### Liveness: not trusting the database blindly (`isLive`, `activeCallOf`)
If an API instance crashes, its sockets vanish without running any disconnect handler, so their
calls stay `ringing`/`ongoing` in MongoDB and both people would look "busy" forever. Before
saying someone is busy, `activeCallOf` checks each active call:
- ringing: is the caller's socket still connected, and is it younger than ring time + 10 s?
- ongoing: are both sockets still connected?
A call that fails the check is finished on the spot (`disconnected`). `hub.socketAlive` uses
`io.in(socketId).fetchSockets()`: every socket is in a room named after its own id, and with the
Redis adapter (M7) `fetchSockets` asks all instances.

### Timers that belong to one process
The 30-second ring timer is a `setTimeout` on the instance that created the call, stored in a
`Map` so `accept`/`finish` can cancel it. `unref()` so it never keeps the process alive. If the
instance dies, the timer dies with it; the liveness check (40 s rule) covers that.

### Recording attempts that never rang
Calling someone busy or offline creates a final call (`busy` / `missed`) and a `call_missed`
notification, then throws `BUSY` / `UNAVAILABLE` so the caller sees why. Like a phone: you see
"missed call" even if your phone was off.

### Errors that don't leak existence
`loadCall` finds the call only if you are a participant; otherwise it throws the same
`CALL_NOT_FOUND` as a call that doesn't exist, so call ids can't be probed.

### Batch loading for the history (no N+1)
`list` loads a page of calls, collects every peer id, then loads all those users in **one**
`User.find({ _id: { $in: ids } })` and joins them with a `Map`. A query per row (N+1) would make a
20-row page cost 21 queries.

## Block by block
- **`DEFAULT_RING_MS`**, **`CallEndReason`** (`declined`, `cancelled`, `timeout`, `hangup`,
  `disconnected`, `answered_elsewhere`), **`SignalData`**, **`CallView`** (what a client sees:
  no socket ids; `direction` and `peer` depend on who asks).
- **`createCallService({ images, hub, logger, notifications, ringMs })`**:
  - `viewOf`, `peerOf`, `toView`: build the client view; `toView` loads the peer's summary.
  - `finish`: described above.
  - `isLive`, `activeCallOf`: liveness (above).
  - `areFriends`: `User.exists({ _id: a, friends: b })`, one indexed lookup.
  - `loadCall`: participant-only find.
  - **`invite`**: not yourself (`CANNOT_CALL_SELF`), only friends (`NOT_FRIENDS`), not while you
    are on a live call (`ALREADY_IN_CALL`), then busy / offline handling, then create the ringing
    call, start the timer, `call:incoming` to the callee, return the caller's view.
  - **`accept`**: atomic `ringing → ongoing` with `calleeSocket` and `answeredAt`. If nothing
    matched: 404 if it isn't your call, else `CALL_NOT_RINGING`. Then cancel the timer,
    `call:accepted` to the caller's tab, `answered_elsewhere` to your other tabs.
  - **`decline`**: callee only (`NOT_CALLEE`), `ringing → declined`.
  - **`hangup`**: ringing + caller → `missed` (cancelled); ringing + callee → `declined`;
    ongoing → `ended`; already final → nothing.
  - **`signal`**: the socket-scoped lookup, then forward to the other socket.
  - **`socketGone`**: every active call this socket was in ends (`missed` if ringing,
    `ended` if ongoing).
  - **`list`**: cursor-paginated history (same time cursor as the feed) with batch-loaded peers.
  - **`close`**: clear all ring timers (shutdown, tests).
- **`deleteCallsOf(userId)`**: used by account deletion; removes the history on both sides.

## What would break if removed
- The status in the update filters: accept and cancel at the same moment could both "win": the
  caller sees "cancelled" while the callee sees a connected call with nobody on it.
- Socket-scoped `signal`: any participant's other tab, or anyone who learned a call id, could
  inject an SDP offer into someone else's call.
- `answered_elsewhere`: your phone would keep ringing after you answered on your laptop.
- The liveness check: after one server crash, the people who were on calls could never call or be
  called again until someone edited the database.
- The ring timer: an unanswered call would ring until the caller gave up; no "missed call" note.
- Clearing the timer in `finish`/`accept`: an answered call would be marked missed 30 s later
  (harmless thanks to the status filter, but it would send a wrong notification attempt).
