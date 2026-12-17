# `server/src/realtime/events.ts`: the typed list of every socket event

## What this file is for
One place that names every Socket.IO event and its payload. Socket.IO's TypeScript generics take
these maps, so `socket.emit('mesage:new', ...)` (typo) or a payload with a missing field is a
compile error. The client has a copy of the same types. The human-readable version is
`docs/SOCKET_EVENTS.md`.

## Concepts first used here

### Events and acknowledgements
Socket.IO messages are **events**: a name plus data, in either direction. An event can carry a
callback as its last argument; the other side calls it to reply. That reply is an
**acknowledgement** ("ack"), which turns a one-way event into request/response. Hostel analogy:
on the intercom you can just announce something (event), or ask and wait for "got it" (ack).

### Discriminated union for results
```ts
type Ack<T> = ({ ok: true } & T) | { ok: false; error: { code; message } };
```
Checking `res.ok` narrows the type: inside `if (res.ok)` TypeScript knows `res.message` exists;
in the `else` it knows `res.error` exists. `& T` adds the success fields to `{ ok: true }`.

### Event maps as interfaces of functions
`ServerToClientEvents` lists `'event-name': (payload) => void`. Socket.IO reads the parameter
types to type-check `emit` and `on`. `ClientToServerEvents` functions with an `ack` parameter
must be emitted with a callback (`ack?:` makes it optional for `message:read`).

### Rooms named by prefix
`userRoom(id)` → `user:<id>`, `chatRoom(id)` → `chat:<id>`. Helper functions prevent typos
like `chat-123` vs `chat:123` (which would silently send to an empty room).

## Block by block
- **`Ack`**, **`Receipt`** (`chatId, userId, lastDeliveredSeq, lastReadSeq`), **`PresenceInfo`**
  (`userId, online, lastSeenAt`).
- **`ServerToClientEvents`**: `message:new`, `chat:new`, `chat:removed`, `chat:member_left`,
  `receipt`, `typing`, `presence`, `notification:new`, `friends:changed`.
- **`ClientToServerEvents`**: `message:send` (ack required), `message:delivered`,
  `message:read` (ack optional), `typing`, `presence:get` (ack required).
- **`SocketData`**: what the server keeps on each socket: `userId`, set by the auth middleware.
- **Room helpers**.

## What would break if removed
Nothing at runtime (types are erased), but every emit and handler would be untyped: renaming an
event or a field would no longer show the places that need changing.

## Updated in M6

- Server → client: `call:incoming` (a `CallView`), `call:accepted { callId }`,
  `call:ended { callId, status, reason }`, `call:signal { callId, data }`.
- Client → server: `auth:refresh` (ack `{ expiresAt }`), `call:invite` (ack `{ call }`, required),
  `call:accept`, `call:decline`, `call:hangup` (optional acks), `call:signal` (no ack: dozens are
  sent per call and the sender can't do anything useful with a failure).
- `SocketData.expiresAt`: the current token's expiry in ms, read by the expiry timer.
- The client keeps its own copy (`client/src/realtime/events.ts`); the compiler checks both sides
  use the same names and payloads.

## Updated in M7
New server → client event `'session:ready': () => void`: "you are in your rooms now; anything
missed can be fetched safely". It is sent after setup, and again after the server recovers from a
Redis outage.
