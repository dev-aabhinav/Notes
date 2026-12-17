# `server/test/helpers/app.ts`: building apps and users for tests

| Helper | What it does |
|---|---|
| `testEnv` | a full valid config run through the real `loadEnv` (so tests use validated config), with fake secrets and `LOG_LEVEL: silent` |
| `createTestApp(rateLimits?)` | new app + `ConsoleEmailSender`; rate limits 1000 unless overridden |
| `latestCode(email, to)` | regex `\b(\d{6})\b` on the newest email to `to`: reads the code like a user would |
| `refreshCookie(res)` | finds `huddle_rt=...` in `Set-Cookie` and returns just `name=value` to send back |
| `newUserInput(overrides)` | unique name/username/email per call (counter + random suffix) so tests never collide |
| `signupAndVerify(t)` | full sign-up + verify through the real endpoints; returns user, access token, cookie |

Why go through the real endpoints instead of inserting users directly? It tests the real flow and
keeps tests honest: if sign-up breaks, every test that depends on it fails loudly.

---

## Updated in M2
- `testEnv` has a fake Cloudinary account (`CLOUDINARY_CLOUD_NAME: 'huddle-test'`), so image URLs
  are predictable in assertions.
- `createTestApp({ rateLimits?, media? })` now takes an options object. `media` defaults to a new
  `FakeMediaStore`; `media: null` simulates "Cloudinary not configured". Returns `{ app, email, media }`.
- Distinguishing "not passed" (`undefined`) from "explicitly null" is why the code checks
  `options.media === undefined` rather than `options.media ?? new FakeMediaStore()` (`??` would
  replace `null` too, and the 503 test could never happen).

## Updated in M5
`createTestApp` now uses `buildApp` and also returns `hub` and `chats`, so
`startRealtimeServer` can attach Socket.IO to the very same services the REST routes use (one
hub: a REST image upload broadcasts to sockets connected in the same test).

## Updated in M6

`callRingMs` option passed through to `buildApp`, and `calls` returned with the app.

## Updated in M7
`createTestApp` accepts `redis`, passed to `buildApp`, so a test app can use shared rate-limit
counters.
