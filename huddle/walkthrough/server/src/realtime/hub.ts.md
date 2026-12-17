# `server/src/realtime/hub.ts`: how services talk to sockets without knowing about them

## What this file is for
Services (chats, notifications, friends, auth) need to push events: "tell these users X", "tell
everyone in this chat Y", "close this user's sockets". The hub gives them those five verbs.
Services never import Socket.IO.

```mermaid
flowchart LR
    CS[chats service] --> H[hub]
    NS[notifications service] --> H
    FS[friends service] --> H
    AS[auth service] --> H
    H -- "io.to(room).emit" --> IO[Socket.IO server]
    IO --> R1["room user:&lt;id&gt;"]
    IO --> R2["room chat:&lt;id&gt;"]
```

## Concepts first used here

### Rooms
A room is a named group of sockets. `io.to('chat:42').emit(...)` reaches every socket in it.
Every socket joins `user:<its user>` (so "send to Asha" reaches all her tabs and her phone) and
`chat:<id>` for each of her chats. Hostel analogy: the intercom has a channel per room
(`user:`) and a channel per club (`chat:`); the office presses one button to speak to a whole club.

### A no-op until attached (late binding)
`createHub()` starts with `io = null`; every method returns early until `attach(io)` is called.
REST-only tests build the app without a socket server, and the services still work: their
"push" calls just do nothing. In `server.ts` and the realtime tests, the socket server attaches
itself. This is dependency injection with a "null object" default.

### Server-side room changes (`socketsJoin` / `socketsLeave`)
When a chat is created, the members' **already open** sockets must start receiving it.
`io.in(userRooms).socketsJoin(chatRoom)` moves them without them reconnecting. Doing it through
rooms (not by looping over socket objects in memory) matters in M7: with the Redis adapter the
same call reaches sockets connected to the other server instance.

### `disconnectSockets(true)`
Closes every socket in a room. `true` closes the underlying connection too. Used on "log out
everywhere", password change/reset and account deletion, so an open tab stops receiving
messages immediately instead of after up to 15 minutes.

### Generic rest parameters
`toUsers<E>(ids, event: E, ...args: Args<E>)`: `Args<E>` is the parameter list of that event's
function in `ServerToClientEvents`, so `toUsers(ids, 'presence', wrongShape)` does not compile.

## Block by block
- **`IoServer`**: the typed Socket.IO server type (shared with `socket.ts`).
- **`attach`**: called once by `attachSocketServer`.
- **`toUsers`**: emit to the `user:` rooms of several users at once (one emit; a socket in two of
  those rooms still gets it once).
- **`toChat`**: emit to a chat room.
- **`joinChat` / `leaveChat`**: move users' sockets in or out of a chat room.
- **`disconnectUser`**.

## What would break if removed
- Without the hub, services would import the socket server directly, so every REST test would
  need a running socket server, and an import cycle would appear (socket → chats → socket).
- Without `joinChat`, a new chat would reach its members only after they reconnect.
- Without `disconnectUser`, a revoked session keeps receiving messages until its token expires.

## Updated in M6: one-socket emits and liveness

- **`toSocket(socketId, event, ...)`**: `io.to(socketId)`. Every socket is automatically in a
  room named after its own id, so a single tab can be addressed like a room. Used for
  `call:accepted` and `call:signal`.
- **`toUserExcept(userId, socketId, ...)`**: `io.to(userRoom).except(socketId)`: all my tabs but
  the one that answered (`answered_elsewhere`).
- **`socketAlive(socketId)`** and **`userConnected(userId)`**: `io.in(room).fetchSockets()` and
  check the length. `fetchSockets` returns the sockets in a room; with the Redis adapter (M7) it
  asks every instance and waits for their answers, so the same code stays correct when scaled
  out. It is a network round trip there, so it is used only at call setup, not per message.
- What would break if removed: per-socket signaling (offers would go to every tab), the
  busy/offline checks, and the crashed-server cleanup.
