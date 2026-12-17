# `server/src/routes/calls.ts`: REST for calls

## What this file is for
Two read-only endpoints behind login: the call history and the ICE servers. Everything live
(ringing, answering, signaling) is on the socket.

## Concepts first used here

### `Cache-Control: no-store`
Tells the browser (and any proxy) not to keep the response at all. The ICE response contains a
TURN password that expires; a cached copy could be reused after expiry (calls fail) or read later
from disk. Hostel analogy: the warden's day pass is handed over at the desk and never pinned to
the notice board.

### Why login is required for ICE servers
Anyone who can fetch TURN credentials can relay traffic through our TURN server. Requiring a
logged-in user (the router is mounted behind `requireAuth`) limits that to our users.

## Block by block
- **`GET /`**: `paginationQuery` (limit ≤ 50, cursor) → `calls.list` → `{ items, nextCursor }`.
- **`GET /ice-servers`**: `no-store`, then `iceServersFor(env, userId)`.

## What would break if removed
- `no-store`: a browser could show a call failing because it reused a stale, expired TURN password.
- Mounting behind login: strangers could use our relay.

## Updated in M8

- Dependencies are now `{ calls, iceServers: IceServerProvider }`.
- `GET /ice-servers` became `async` because Cloudflare needs a network call:
  `res.json(await iceServers(authUserId(req)))`. Express 5 forwards a rejected promise to the
  error handler by itself, but the provider never rejects anyway (it falls back to STUN).
- Still `Cache-Control: no-store`: credentials are per user and short-lived; no browser or proxy
  should keep a copy.
