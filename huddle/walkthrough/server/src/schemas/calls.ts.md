# `server/src/schemas/calls.ts`: what call events may contain

## What this file is for
Zod schemas for the call socket events and `auth:refresh`. Every payload is parsed with one of
these before the handler runs (the `on` wrapper in `realtime/socket.ts`).

## Concepts first used here

### Discriminated union (`z.discriminatedUnion('type', [...])`)
A signal is either `{ type: 'offer' | 'answer', sdp }` or `{ type: 'candidate', candidate }`.
A discriminated union looks at one field (`type`) to decide which shape to check, so the error
messages are precise and TypeScript narrows the type afterwards: inside `if (data.type ===
'candidate')`, `data.candidate` exists.

### SDP and ICE candidates (what is being validated)
- **SDP** (Session Description Protocol): a text block listing what a browser can send and
  receive: codecs, media lines, encryption fingerprints. The **offer** is the caller's SDP, the
  **answer** the callee's reply. A real one is a few kilobytes.
- **ICE candidate**: one possible network path to reach a browser ("UDP 192.168.1.5:54321",
  "relay via TURN at ..."). Each browser finds several and sends them over as it finds them.
The server never reads either; it only checks shape and size and forwards them.

### Size caps as abuse protection
`sdp ≤ 20,000` characters, `candidate ≤ 2,000`. Without caps, someone in a call could use the
relay to push large payloads to the other person's browser. The socket's 64 KB frame limit is a
second line of defence.

### `.nullable().optional()`
The browser's `RTCIceCandidate.toJSON()` may send `sdpMid: null` or leave it out, depending on the
browser. Accepting both avoids rejecting real candidates.

## Block by block
- **`callInviteSchema`**: `{ calleeId: ObjectId string, kind: 'audio' | 'video' }`.
- **`callIdSchema`**: `{ callId }` for accept, decline and hang-up.
- **`signalDataSchema`**: the union above, with the browser's candidate fields
  (`candidate`, `sdpMid`, `sdpMLineIndex` 0–64, `usernameFragment`).
- **`callSignalSchema`**: `{ callId, data: signal }`.
- **`authRefreshSchema`**: `{ token }`, up to 4,000 characters (a JWT is a few hundred).

## What would break if removed
- The union: a client could send `{ type: 'offer' }` with no SDP, and the other browser would
  throw when trying to use it.
- The caps: the relay becomes a way to send large data to someone.
- `objectIdField` on ids: a malformed id would reach Mongoose and throw a cast error (500 instead of 400).
