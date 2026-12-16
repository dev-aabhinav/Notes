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
