# `client/src/test/fakeSocket.ts`: a fake Socket.IO client where the test plays the server

## What this file is for
Component tests need real-time behaviour (acks, pushed events, reconnects) without a server.
`FakeSocket` implements the parts of the socket.io-client API the app uses, and lets the test act
as the server.

## Concepts first used here

### Test doubles: a "fake"
A **fake** is a working, simplified implementation (unlike a mock, which only records calls).
The app calls `on`, `emit`, `connect`, `timeout(ms).emitWithAck(...)` exactly as on a real socket.
The test controls the other side:
- `serverEmit(event, data)`: push an event to the app (a new message, a receipt, typing...);
- `respond = (event, data) => ...`: decide how acks are answered; throwing simulates a timeout;
- `sent(event)`: what the app emitted (e.g. the `clientMessageId` of each attempt);
- `drop()`: simulate the connection dropping (fires `disconnect`), then `connect()` again.

### Async like the real thing
`connect()` uses `queueMicrotask` so `connect` fires after the current code finishes, as with a
real network. A fake that connected synchronously could hide ordering bugs.

### `asSocket()`
Returns the fake typed as `HuddleSocket` (one cast in one place), so the rest of the tests stay typed.

## What would break if removed
The chat UI tests would need a real API and socket server, making them slow and flaky.

## Updated in M7
`connect({ ready })` also fires `session:ready`, unless `ready: false`. A test can then check that
nothing is fetched between `connect` and `session:ready`.
