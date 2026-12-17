# `server/src/realtime/presence.ts`: who is online (the in/out board)

## What this file is for
Tracks how many sockets each user has open. It answers three things: "did this connection bring
the user online?", "did this disconnection take them offline?", and "is X online?".

## Concepts first used here

### Counting connections, not a flag
Hostel analogy: the in/out board at the gate. If a student came in through two gates (laptop and
phone), they are "in" until **both** have left. A yes/no flag breaks with two tabs: closing one
would mark you offline while the other is open. So we keep a `Set` of socket ids per user:
- `connect` adds the id and returns `true` only when the set went from 0 to 1 (came online).
- `disconnect` removes it and returns `true` only when the set became empty (went offline).
Only those transitions are broadcast to friends; extra tabs make no noise.

### A `Set` instead of a counter
A counter could go wrong if the same socket were "disconnected" twice (it would go to −1). A
`Set` of ids makes both operations idempotent: deleting an id that isn't there returns `false`.

### An interface for a later swap
`PresenceStore` is an interface; `createMemoryPresence()` is one implementation, kept in this
process's memory. With two API instances (M7), each would only see its own sockets, so the M7
version keeps the same counts in Redis. Callers don't change. Methods are `async` already,
because Redis calls will be.

### Why presence is not stored in MongoDB
If the server crashes, nobody runs "disconnect", and a stored `online: true` would stay wrong
forever. In-memory state disappears with the process, which is exactly right: no process, no
connections. (Redis in M7 adds expiry for the same reason.)

## Block by block
- **`PresenceStore`** interface with doc comments for each return value.
- **`createMemoryPresence`**: `Map<userId, Set<socketId>>`; deletes the map entry when a set empties
  (so the map doesn't grow with users who left).

## What would break if removed
- Counting per user: two tabs → closing one shows you offline to friends.
- The interface: M7 would have to change every caller.

## Updated in M7: a Redis version, heartbeats, and restore

The memory version became wrong with two instances: each one counted only its own sockets. Now
there are two implementations of `PresenceStore` (the interface paid off: callers did not change).

**`createRedisPresence`** keeps:
- `<ns>:presence:<userId>`: a **hash**, a small map stored under one key. Its fields are socket
  ids, and each value is the instance that holds that socket.
- `<ns>:instance:<instanceId>`: a **heartbeat** key with a 15 s expiry, rewritten every 5 s.

New concepts:
- **MULTI (a transaction).** `HSET` then `HLEN` run back to back, with nothing from another client
  in between. If two instances add a user's first two sockets at the same moment, exactly one of
  them sees count = 1 and announces "online". The contract test runs 10 at once.
- **Heartbeats against crashes.** An instance that crashes never runs disconnect handlers, so its
  entries would say "online" forever. Hostel analogy: each block's warden signs the register every
  few minutes. A block whose signature is stale is assumed empty, and its names are wiped from the
  board. `prune(userId)` deletes entries whose instance has no heartbeat, before counting.
- **The alive cache (2 s).** It avoids asking Redis "is instance X alive?" for every user.
- **`.unref()` on the heartbeat timer.** The timer alone does not keep Node running, so tests and
  shutdown are not blocked by it.
- **`close()`.** It stops the timer and deletes this instance's heartbeat at once ("this block is
  closed now").
- **`restore(entries)` (added after the Redis outage drill).** When Redis comes back (possibly
  empty), it writes the heartbeat FIRST, then lists the open sockets again. Without the heartbeat
  first, other instances would prune the restored entries straight away. It returns the users who
  count as online again, so their friends can be told. The memory version returns `[]`, because
  process memory cannot be lost while the process lives.

What would break: without heartbeats, a crash leaves users online forever. Without MULTI, two
simultaneous first tabs could both (or neither) announce "online".
