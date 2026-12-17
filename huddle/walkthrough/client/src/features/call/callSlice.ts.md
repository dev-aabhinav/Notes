# `client/src/features/call/callSlice.ts`: what the call screens draw

## What this file is for
The Redux part of a call: the plain, serialisable facts the UI renders. At most one call
(`current`), or `null`.

## Concepts first used here

### Phases
`ringing` (outgoing "Calling…" or incoming "X is calling"), `connecting` (answered, WebRTC being
set up), `connected` (media flowing), `ended` (shows why for a moment). The overlay picks its
layout from the phase and direction.

### What is NOT here and why
The `RTCPeerConnection` and the `MediaStream`s. Redux state must be plain data: it is copied
(Immer), compared for re-renders, and shown in devtools. A live browser object can't be copied
and would be mutated behind Redux's back. They live in the call manager.

### `id: null` for a moment
An outgoing call exists in the UI ("Calling…") before the server has answered the invite with an
id, so the screen appears instantly.

### Resetting on logout
`extraReducers` listens for `loggedOut` and returns the initial state, like the other slices, so
the next user of the browser sees no call.

## Block by block
- **`CallPhase`**, **`ActiveCall`** (`id`, `kind`, `direction`, `peer`, `phase`, `endedMessage`,
  `muted`, `cameraOff`, `connectedAt` as an ISO string for the timer).
- **Reducers**: `callStarted` (replace), `callUpdated` (merge a partial update), `callCleared`.

## What would break if removed
- The slice: every component would need to subscribe to the manager for every detail.
- The logout reset: a ringing call screen could survive into the next user's session.
