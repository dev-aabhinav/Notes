# M6 summary: 1:1 voice and video calls (WebRTC)

## What was built and why

| Built | Why |
|---|---|
| `Call` documents with statuses `ringing → ongoing → ended`, plus `missed`, `declined`, `busy`; every transition one atomic `findOneAndUpdate` filtered by the expected status | the database decides races (accept vs. cancel, two tabs accepting): exactly one wins, across instances (ADR 0030) |
| Calls bound to two socket ids (`callerSocket`, `calleeSocket`); all callee tabs ring, but `call:accepted` and every `call:signal` go to one socket only | signaling reaches exactly the tab holding the `RTCPeerConnection`; nobody else can inject an offer |
| One `call:signal` event for offer, answer and ICE candidates; schema-checked, size-capped, 200 per socket per 10 s | one handler, one limit; the server never parses SDP |
| 30 s ring timeout; busy and offline calls recorded; `call_missed` notification for every unanswered call | phone-like behaviour; the callee knows someone tried |
| Liveness check (`fetchSockets`) that finishes calls whose sockets are gone | a crashed server can't leave people "busy" forever |
| Disconnect of a call socket ends the call; the client ends its call on reconnect | simple, testable failure behaviour |
| `auth:refresh`: the client refreshes 60 s before token expiry and hands the new token to the open socket | calls aren't cut by the 15-minute token (ADR 0029 amendment) |
| `GET /api/calls/ice-servers`: STUN list + TURN credentials (HMAC of `expiry:userId`, 1 h), behind login, `no-store` | the TURN secret never reaches a browser; leaked credentials expire (ADR 0009 amendment) |
| coturn in Docker Compose (`--profile turn`) | the relay path can be tested locally without any account |
| `GET /api/calls`: history with direction, peer, duration; account deletion removes it | the calls page |
| Client call manager (plain TS, injected browser APIs), `callSlice` for UI state, streams via `useSyncExternalStore` | live browser objects stay out of Redux; the whole flow is unit-testable with fakes |
| UI: ringing card on any page (alertdialog, tab title), full-screen call view, mute/camera, call buttons in direct chats, `/calls` page, missed-call notification | |
| Tests: server 195 (21 new), client 47 (18 new), **Playwright e2e: two real Chromium browsers** (3 tests, separate CI job) | real media flowing is only provable in a real browser |
| Benchmark: 50 calls direct + 50 TURN-only, saved in `bench/results/2026-12-17-call-setup.md` | the first measured number for the resume, with its limits written down |
| Docs: SOCKET_EVENTS calls section, API calls, ARCHITECTURE section 7 (sequence + state diagrams), ADR 0030, amendments to 0008/0009/0029, SECURITY v6, README, CREDITS | |

```mermaid
sequenceDiagram
    participant A as Alice's tab
    participant S as API (warden)
    participant B as Bob's tab
    A->>A: getUserMedia
    A->>S: call:invite
    S->>B: call:incoming (all Bob's tabs)
    B->>B: getUserMedia, ICE servers, new RTCPeerConnection
    B->>S: call:accept
    S->>A: call:accepted
    A->>A: ICE servers, new RTCPeerConnection, createOffer
    A->>S: call:signal offer
    S->>B: offer
    B->>S: call:signal answer
    S->>A: answer
    A-)B: ICE candidates both ways, through S
    A-->>B: audio/video directly (DTLS-SRTP), or via TURN
```

Measured (two browsers on **one machine over loopback**, 50 calls each, 2026-12-17): Accept → both
connected, median 68 ms / p95 80 ms direct, 178 / 192 ms TURN-only. This is software overhead,
**not** a real-network number; "real network" is still "not measured yet".

## Key decisions and trade-offs

1. **Call state in MongoDB, not in memory or Redis.** Slower per step than a `Map`, but correct
   with two instances and after restarts, and the history is the same document. Each signal costs
   one indexed read.
2. **Per-socket routing.** More bookkeeping (two socket ids per call), but "this tab is in the
   call" is explicit and enforceable.
3. **End the call on any disconnect** instead of ICE-restart and re-attach. A blip drops the call;
   accepted for simplicity and clear tests.
4. **Liveness check at decision time** instead of a background sweeper or heartbeats per call.
5. **Ring timers per instance** with the liveness check as the safety net (no job queue).
6. **Token refresh on the open socket** instead of reconnecting: keeps the socket id, keeps the
   "never outlives its token" rule.
7. **coturn's shared-secret credentials** now; Cloudflare's API-issued credentials need a second
   source in M8 (owner approval first).
8. **Accepted gaps:** two people calling each other at the same instant both ring; IP addresses are
   visible to the peer and to public STUN servers (normal for WebRTC; forcing relay would hide
   them at a bandwidth cost).

## Bugs and lessons from M6 (good interview stories)

- **A test that couldn't fail.** "The callee creates its peer before accepting" was first tested
  only at the end of the flow. Reversing the order in the code still passed. The test now records
  the number of peers at the moment the accept is sent, and fails on the reversed order.
- **A flaky test that was a real ordering fact.** The ring-timeout test counted notifications right
  after `call:ended` and failed about one run in ten: the server sends `call:ended` before it
  stores the notification. Fix: wait for `notification:new`. Found by rerunning until it reproduced,
  not by adding a delay.
- **The rate limit hit the e2e tests.** Creating users per test got `429` on the third test. The
  limit was right; the tests now share one logged-in pair.
- **Proving the relay is real.** Relay-only mode passed. To be sure it wasn't silently using a
  direct path, the same test was run with a wrong TURN secret: it failed. Only then was the relay
  claim written down.
- **Docs checked against code.** Two doc mistakes were caught while writing these notes:
  `auth:refresh` returns an ISO date (not milliseconds) and its ack is optional; and the callee's
  real order is camera → ICE servers → peer.

## How to run it

```bash
docker compose up -d --wait mongo redis
```
```bash
npm run dev:server
```
```bash
npm run dev:client
```
Two windows (normal + private), two users who are friends, open their chat, press 🎥 in one
window and Accept in the other. Fake-camera browsers: use the e2e tests.

TURN locally:
```bash
docker compose --profile turn up -d turn
```
and in `server/.env` uncomment the `TURN_URLS` and `TURN_SECRET` lines from `.env.example`.

End-to-end tests (start their own API and web app):
```bash
npm run e2e
```
Benchmark:
```bash
CALLS=50 npx playwright test -c bench/playwright.call-setup.config.ts
```

## 10 interview questions (with model answers)

1. **Walk me through how a WebRTC call is set up in your app.**
   The caller gets camera and mic, then sends `call:invite` over the authenticated socket. The
   server checks friendship and that nobody is busy, stores a ringing call and rings all the
   callee's tabs. When one tab accepts, it first prepares its own media and peer connection, then
   the server marks the call ongoing and tells the caller's tab. The caller creates an SDP offer,
   the callee answers, and both trickle ICE candidates through the server. Once ICE finds a
   working path, media flows directly between the browsers, encrypted with DTLS-SRTP, or through
   TURN if no direct path exists.

2. **What are STUN and TURN, and when is each needed?**
   Behind NAT a browser only knows its private address. STUN is a server that tells it its public
   address and port, which is enough for most home networks. When both sides are behind strict
   (symmetric) NATs or firewalls that block UDP, no direct path exists, and TURN relays the media.
   TURN always works but every byte passes through it, so it costs bandwidth and needs credentials.

3. **How do you stop strangers from using your TURN server?**
   No fixed password. My API issues credentials only to logged-in users: the username is
   "expiry time:user id" and the password is an HMAC of it with a secret only the API and TURN
   server know. TURN recomputes the HMAC and rejects expired usernames, so a leaked pair works for
   an hour at most, and the response is marked no-store.

4. **What happens if the callee accepts at the exact moment the caller hangs up?**
   Both actions are single atomic updates that only match if the call is still ringing. MongoDB
   applies one first; the other finds no matching document. If accept wins, the caller's hang-up
   then ends an ongoing call; if cancel wins, the accept gets "call no longer ringing". There is
   never a half-state, and it works the same across several server instances.

5. **Your user has the app open in three tabs. What happens on an incoming call?**
   All three ring, because the invite goes to the user's room. The tab that accepts is recorded in
   the call; the other two get `call:ended` with `answered_elsewhere` and stop ringing. From then
   on the offer, answer and candidates only travel between the caller's tab and that one tab, and
   the server drops signals from any other socket.

6. **What is trickle ICE, and what bug can it cause?**
   Sending each ICE candidate as soon as it's found instead of waiting for all of them, which
   makes setup faster. The risk is ordering: a candidate can arrive before the offer or answer has
   been applied, and `addIceCandidate` fails without a remote description. I buffer early
   candidates and add them right after `setRemoteDescription`; a unit test delivers candidates
   first and fails if the buffer is removed.

7. **What if your server crashes in the middle of a call?**
   Media keeps flowing peer to peer for a moment, but the sockets drop, and the clients end the
   call on reconnect. The crashed server's calls stay "ongoing" in the database because no
   disconnect handler ran. So before deciding someone is busy, I check with Socket.IO whether the
   call's sockets still exist and finish stale calls on the way. A test simulates exactly this
   with fake socket ids.

8. **Access tokens last 15 minutes and the socket closes at expiry. How do calls survive?**
   The client refreshes its session a minute before expiry and sends the new token over the open
   socket with `auth:refresh`. The server verifies it like a handshake token, checks it's the same
   user, and moves the expiry timer. Reconnecting instead would give the socket a new id, and the
   call is bound to the socket id.

9. **How did you test WebRTC?**
   Three layers. Unit tests inject fake `getUserMedia` and `RTCPeerConnection` and drive every
   path, including out-of-order candidates and failures. Server tests use real sockets against a
   real server and database for the signaling rules. And Playwright runs two real Chromium browsers
   with fake camera devices that call each other and wait until each remote video is actually
   playing frames, also with TURN forced, in CI.

10. **What numbers do you have and what do they mean?**
    Fifty calls per mode between two browsers on one machine: from Accept to both sides connected,
    median 68 ms direct and 178 ms when forced through TURN. It's loopback, so it measures software
    overhead (signaling round trips, ICE checks, DTLS handshake), not real networks; I say that
    whenever I quote it. TURN adds about 110 ms here because each side first allocates a relay.

## 5 teach-back questions for you (answer in chat)

1. Draw the call state machine from memory and, for each arrow, name the event or situation that
   causes it and which side gets which `call:ended` reason.
2. Using the hostel analogy (windows, warden, asking someone outside, passing notes through the
   warden), explain what SDP, ICE candidates, STUN and TURN each are, and which of them our
   server ever sees.
3. In `callManager.accept()`, why is the peer connection created before `call:accept` is sent?
   Describe the exact failure if the two lines were swapped, and how the unit test detects it.
4. A TURN username is `1797451200:abc123` and the password is an HMAC of it. What does coturn do
   with them, why can't a user change the expiry, and why does the API response say `no-store`?
5. Explain how the server knows a call is stale after a crash. Why is `fetchSockets` used instead
   of checking an in-memory set, and what changes about it in M7?
