# `client/src/calls/callManager.ts`: WebRTC in the browser

## What this file is for
Runs one 1:1 call from the browser's side: asks for the camera and microphone, sends the
invite, creates the `RTCPeerConnection`, makes or answers the SDP offer, trickles ICE
candidates, tracks the connection state, and cleans everything up when the call ends. React
components only call its methods (`start`, `accept`, `hangup`, ...) and read state.

Hostel analogy: the two rooms talk through their windows (WebRTC). This module is the person in
the room who opens the window, writes the notes for the warden (signaling), reads the replies,
and shuts the window when the call is over.

```mermaid
sequenceDiagram
    participant UI as React
    participant M as callManager
    participant S as Socket.IO
    participant P as RTCPeerConnection
    UI->>M: start(peer, 'video')
    M->>M: getUserMedia (camera light on)
    M->>S: call:invite (ack → call id)
    S-->>M: call:accepted
    M->>S: GET ice-servers (REST)
    M->>P: new RTCPeerConnection, addTrack
    M->>P: createOffer, setLocalDescription
    M->>S: call:signal offer
    P-->>M: onicecandidate → call:signal candidate (each one)
    S-->>M: call:signal answer → setRemoteDescription, add buffered candidates
    P-->>M: connectionState 'connected' → phase connected
    P-->>M: ontrack → remote stream → <video>
```

## Concepts first used here

### `getUserMedia`
`navigator.mediaDevices.getUserMedia({ audio, video })` asks the user for permission and returns
a **MediaStream** with one **track** per device (an audio track, a video track). Stopping every
track (`track.stop()`) releases the device and turns the camera light off. The caller asks for
media **before** inviting, so the permission prompt shows while the call rings, and a blocked
camera ends the call before anyone is rung.

### `RTCPeerConnection`, offer and answer
The browser object that does the actual call. The flow:
1. both sides `addTrack` their local tracks;
2. the caller `createOffer()` → SDP describing what it can send and receive → `setLocalDescription`;
3. the offer reaches the callee, which `setRemoteDescription(offer)`, `createAnswer()`,
   `setLocalDescription(answer)`, and sends the answer back;
4. the caller `setRemoteDescription(answer)`.
Now both know the codecs and encryption keys' fingerprints. Media is encrypted with **DTLS-SRTP**
automatically; there is no unencrypted WebRTC media.

### Trickle ICE and the candidate buffer
While setting up, the peer connection discovers candidates (local addresses, the public address
from STUN, a relay address from TURN) and fires `onicecandidate` for each. **Trickle ICE** sends
each one immediately instead of waiting for all of them, which saves seconds. The other side calls
`addIceCandidate` for each. A candidate can only be added after the remote description is set, but
signals can race (a candidate may arrive before the offer is processed), so early ones go into
`pendingCandidates` and are added, in order, right after `setRemoteDescription`.

### The callee prepares before accepting
`accept()` gets media and creates the peer connection **before** emitting `call:accept`. The
caller sends the offer as soon as it hears `call:accepted`; if the callee created its peer later,
the offer could arrive with nothing to receive it and be dropped. Doing it in this order makes
that impossible. A unit test checks that the peer exists at the moment `call:accept` is emitted
(a weaker version of that test passed even with the order reversed, so it was tightened).

### A session token to cancel async work
Many steps await something (the camera prompt, fetching ICE servers, the invite ack). The user
might hang up during any of them. Each call gets a fresh object `token = {}` stored in `session`;
after every await the code checks `session !== token` and, if the call is gone, stops and releases
what it just got (e.g. stops the camera it was just given). Comparing objects by identity is a
cheap "generation number". Without it, a late camera grant could turn the camera on for a call
that was already cancelled.

### `earlyAccept`
The invite's ack carries the call id. In theory `call:accepted` could arrive before that ack
(the callee answering instantly). The manager remembers the accepted id and handles it as soon as
the ack arrives instead of ignoring it.

### State in two places on purpose
Redux (`callSlice`) holds the plain data the screens draw: phase, peer, muted. The
`RTCPeerConnection` and `MediaStream`s are live browser objects that Redux must not hold (not
serialisable, can't be copied or compared). They live in this closure; components read the
streams through `subscribe`/`getMedia` with `useSyncExternalStore` (see `context.ts`).

### Dependency injection for testability
`createCallManager(store, socket, overrides)` takes `getUserMedia`, `createPeerConnection` and
`fetchIceServers` as replaceable dependencies (`CallDeps`). In the browser, `browserDeps` uses the
real APIs. In tests (jsdom has no WebRTC), `fakeWebRTC.ts` passes fakes that record every call
and let the test play the network.

### Mute and camera off without renegotiation
`track.enabled = false` sends silence or black frames over the same connection. Nothing is
renegotiated and the other side's video element keeps working. Removing the track instead would
need a new offer/answer.

### Ending on reconnect
If the socket reconnects mid-call, it has a new socket id, and the server already ended the call
the old id was in (ADR 0030). So the `connect` handler ends the local call ("connection lost")
instead of pretending it continues.

## Block by block
- **`CallDeps`, `CallMedia`, `ACK_TIMEOUT_MS` (10 s)**.
- **`browserDeps`**: real browser APIs; ICE servers via RTK Query with `forceRefetch` (fresh TURN
  credentials every call); `VITE_ICE_TRANSPORT_POLICY=relay` forces TURN-only (used by the
  e2e relay test and the benchmark).
- **`endedText(reason, direction)`**: the words each side sees ("No answer" for the caller,
  "Missed call" for the callee after a timeout).
- **Closure state**: `pc`, `media`, `pendingCandidates`, `earlyAccept`, `clearTimer`, `session`,
  `listeners`.
- **`cleanup()`**: detach handlers, close the peer, stop local tracks, clear streams.
- **`end(message)`**: cleanup, show `phase: 'ended'` with the message, refetch call history
  (`invalidateTags(['Calls'])`), clear the call after 2.5 s.
- **`createPeer(token)`**: fetch ICE servers, create the peer with the transport policy, add
  tracks, wire `onicecandidate` (send), `ontrack` (remote stream), `onconnectionstatechange`
  (`connected` → phase connected with a timestamp; `failed` → hang up "could not connect").
- **`addRemoteDescription`**: set it, then flush buffered candidates.
- **Server events**: `onAccepted` (caller: create peer, make and send the offer), `onSignal`
  (candidate: add or buffer; offer: answer it; answer: set it), `onIncoming` (ring unless already
  in a call), `onEnded` (`answered_elsewhere` → silently stop ringing; otherwise show why).
- **`report`**: any thrown setup error hangs up with "Call failed" instead of a stuck screen.
- **`manager`**: `start`, `accept`, `decline`, `hangup(message?)`, `dismiss`, `toggleMute`,
  `toggleCamera`, `subscribe`, `getMedia`.

## What would break if removed
- The candidate buffer: candidates that beat the offer are lost; on some networks the only
  working path is among them, so the call never connects (a unit test fails without it).
- Creating the peer before accepting: a fast caller's offer is dropped and the call hangs on
  "Connecting…".
- The session token checks: hanging up during the camera prompt leaves the camera on, or revives
  the call.
- Stopping tracks in `cleanup`: the camera light stays on after the call.
- `failed` handling: a call that can't connect shows "Connecting…" forever.
- The `connect` handler: after a network blip the UI shows a call the server already ended.
