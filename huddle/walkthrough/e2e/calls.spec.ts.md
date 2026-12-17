# `e2e/`: two real browsers make calls (`calls.spec.ts`, `users.ts`, `env.ts`, `tsconfig.json`)

## What it is for
Proves, in real Chromium, that a video call connects in both directions with real frames, and
that decline and missed calls behave, through the real API, Socket.IO and React app.

## `users.ts`: setup through the API
- **`createFriends()`**: signs up two users through the API, marks their email verified directly
  in the `huddle_e2e` database (the code only goes to the server log in this mode; the OTP flow has
  its own API tests), logs each in through the API, and has each send a friend request to the
  other: the second request turns into a friendship.
- **`loggedInPage(browser, user)`**: a new context, log in through the real login form.
- **`openChatWith(page, peer)`**: profile → Message → `/chats/<id>`.
Setting up through the API keeps each test about calls, not about sign-up screens.

## `calls.spec.ts`
- **One pair for the whole file** (`beforeAll`), with `mode: 'serial'`. The API allows 5 sign-ups
  and 10 logins per IP per 15 minutes; creating fresh users per test hit that limit (the
  third test got `429`). That's the limit working, so the tests adapt instead of weakening it.
- **`beforeEach`**: Alice in the chat with Bob, Bob on the feed (so we also prove the call rings
  on any page).
- **Video call test**: Alice clicks "Video call Bob" → "Calling…"; Bob's alertdialog → Accept;
  both statuses become "Connected" (set when `RTCPeerConnection.connectionState` is `connected`);
  `expectPlaying` waits until each remote `<video>` has `videoWidth > 0` and `currentTime > 0`,
  i.e. real decoded frames arrived; Bob hangs up → both see "Call ended"; both histories show it.
- **Declined voice call**: Alice sees "Call declined".
- **Cancelled call**: Bob gets "You missed a call from Alice" in notifications.

## How it was checked
- Run several times locally and in CI (separate job). Also run with TURN only
  (`E2E_ICE_TRANSPORT_POLICY=relay` + coturn): passes; with a **wrong TURN secret**: the video
  test fails. That second run proves the relay-only mode really goes through TURN, instead of
  quietly using a direct path.

## `tsconfig.json`
Type-checks the e2e files, the Playwright configs and the benchmark (`npm run typecheck` runs
`tsc -p e2e`). Playwright itself only strips types, like Vite.
