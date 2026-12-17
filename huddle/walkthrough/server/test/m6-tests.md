# M6 tests: `calls.test.ts` (and the TURN additions to `env.test.ts`)

195 server tests after M6 (174 after M5): 19 in `calls.test.ts`, 2 new in `env.test.ts`.
The call tests run a real HTTP + Socket.IO server on a random port with real MongoDB
(`startRealtimeServer`), and real `socket.io-client` sockets play the browser tabs. No WebRTC is
involved: the server only relays text, so the tests send fake SDP strings.

## Patterns first used here

### A short ring time for tests
`startRealtimeServer({ callRingMs: 400 })` makes a call time out after 400 ms instead of 30 s,
so "nobody answers" is a real timeout, not a mocked clock, and the test still takes under a second.
The service takes `ringMs` as a dependency exactly so tests can do this.

### Several tabs = several sockets of one user
`s.connect(b.accessToken)` twice gives two tabs of Bob. Tests check that both ring, that
accepting on one sends `answered_elsewhere` to the other, and that the other tab can't send
signals into the call.

### Simulating a crashed server
The "stale call" test inserts an `ongoing` call whose sockets are `'gone-1'` and `'gone-2'` (ids
that no socket has), exactly what a crash leaves behind. Then a new invite must succeed and the
stale call must be `ended`. Removing the liveness check makes this test fail (checked).

### Waiting for the event that proves the write happened
The ring-timeout test once failed about one run in ten: it counted notifications right after
`call:ended`, but the server sends `call:ended` **before** it stores the notification (the
timer path has no ack to wait for). The fix waits for `notification:new` as well. Lesson: in an
event-driven test, wait for the event that comes after the thing you check, never a fixed delay.

### Mutation checks (a test that can't fail proves nothing)
After writing the tests, three pieces of the service were removed one at a time; each removal
made at least one test fail: the `answered_elsewhere` broadcast, the socket check in `signal`,
and the liveness check.

## What each group proves
- **Ringing:** every callee tab gets `call:incoming` with the right direction and peer; strangers,
  yourself and bad input are refused; an offline friend gives `UNAVAILABLE` plus history and a
  notification; no answer → `missed` with reason `timeout` for both, and a notification; decline
  and cancel end it for both with the right status.
- **Answering:** the calling tab gets `call:accepted`, the callee's other tab gets
  `answered_elsewhere`; only the callee can accept or decline (outsider: `CALL_NOT_FOUND`, caller:
  `CALL_NOT_RINGING` / `NOT_CALLEE`), outsiders can't hang up, and none of that changes the call.
- **Signaling relay:** offer, answer and candidates reach exactly the other call tab; signals
  from a stranger, from the callee's other tab, with 20,001-character SDP, or beyond the rate
  limit (5 per minute in the test server) are dropped.
- **Ending:** either side's hang-up gives `ended` with `answeredAt`/`endedAt`; a call tab
  disconnecting ends it for the other side; a busy callee gives `BUSY` and a `busy` record; the
  crashed-server case above.
- **REST:** history newest first with direction and peer, paged by cursor; ICE servers need a
  login and are STUN-only without TURN settings; the TURN username and HMAC are exactly what
  coturn can verify (the test recomputes the HMAC itself).
- **Token refresh:** a socket opened with a 1-second token and refreshed with a 15-minute one is
  still connected after 1.5 s; another user's token gives `WRONG_USER`, junk gives `TOKEN_INVALID`.
- **Account deletion:** the call history disappears for both people.
- **`env.test.ts`:** a non-`stun:`/`turn:` URL and "TURN URL without secret" both stop startup.
