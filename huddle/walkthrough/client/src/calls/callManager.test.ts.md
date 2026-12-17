# `client/src/calls/callManager.test.ts`: the call flow with fakes

12 tests. Each creates a store, a fake socket (`test/fakeSocket.ts`, which records emits and lets
the test send server events with `serverEmit`) and the fake WebRTC deps, then drives a call.

## Patterns first used here
- **Checking order, not just outcome.** "Accept creates the peer BEFORE emitting `call:accept`"
  is tested by recording `peers.length` inside the fake socket's reply to `call:accept`. The
  first version only checked that a peer existed at the end; with the order reversed it still
  passed (found by deliberately breaking the code), so it was rewritten.
- **Out-of-order network.** Candidates are delivered before the answer; the test checks they
  were held and then added in order. Removing the buffer makes it fail.
- **Releasing devices.** After a refused invite, a hang-up or the other side ending, every fake
  track must be `stopped` and the peer `closed` (= camera light off).

## What the tests cover
Media + invite + offer only after `call:accepted`; candidate buffering; refused invite (busy,
offline) shows the server's message and frees the camera; blocked camera ends before ringing
anyone; cancelling while ringing; accept → media + peer → accept → answer the offer; decline;
`answered_elsewhere`; ignoring a second incoming call; mute and camera off flip `track.enabled`;
remote hang-up cleanup; the remote stream reaching `getMedia()`; `failed` connection hangs up;
a socket reconnect ends the call.
