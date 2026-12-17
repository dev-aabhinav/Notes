# `client/src/realtime/events.ts`: client copy of the socket event types

The same event maps as `server/src/realtime/events.ts`, written against the client's own `Chat`,
`Message` and `AppNotification` types. Note the generic order: on the client a socket is
`Socket<ServerToClientEvents, ClientToServerEvents>` (events it **listens** to first), the
reverse of the server.

Why a copy and not a shared package: the client and server are separate builds with separate
type files; a shared package would add build setup for about 60 lines. The cost: the two must be
kept in sync by hand. `docs/SOCKET_EVENTS.md` is the contract both follow, and the tests on each
side check the shapes they rely on. A shared `packages/types` workspace is an option if it grows.

## Updated in M6

Mirrors the server's new events: `call:incoming`, `call:accepted`, `call:ended`, `call:signal`
(server → client) and `auth:refresh`, `call:invite`, `call:accept`, `call:decline`, `call:hangup`,
`call:signal` (client → server). See the server walkthrough of `events.ts`.

## Updated in M7
The same `session:ready` entry as the server's copy. Both files must stay identical, or the
compiler cannot catch a misspelled event.
