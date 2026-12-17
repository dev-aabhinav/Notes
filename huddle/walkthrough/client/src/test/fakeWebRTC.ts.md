# `client/src/test/fakeWebRTC.ts`: fake camera and peer connection

## What this file is for
jsdom (the fake browser the unit tests run in) has no `getUserMedia` and no `RTCPeerConnection`.
This file provides small stand-ins that record what the call manager does and let the test act as
the network.

## Concepts
- **Fakes, not mocks**: `FakePeerConnection` is a tiny working object (stores the descriptions,
  the added candidates, whether it was closed) instead of a mock that only counts calls. Tests
  assert on its state ("the answer was set", "these candidates were added, in this order").
- **The test plays the network**: `emitCandidate`, `emitTrack` and `setConnectionState('connected')`
  trigger the same handlers the browser would.
- **`fakeCallDeps()`** returns the deps to inject plus the lists of created peers and streams, the
  requested constraints, and `failMedia()` to simulate a blocked camera. `endedDisplayMs: 50`
  keeps "Call ended" short in tests.
- The real thing is tested separately by Playwright in real Chromium (`e2e/`).
