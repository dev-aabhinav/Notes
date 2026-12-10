# M8 tests (257 Vitest tests in total)
- `apps/worker/test/all-in-one.test.ts` (2): real process, 1 and 2 API processes, exactly one worker, clean SIGTERM (worker stops before the API's "Shutdown complete"), exit 0.
- `apps/api/test/demo-reset.test.ts` (2): refuses without the phrase; wipes visitors and reloads only `@example.com` accounts.
- `env.test.ts`: `PORT` fallback, `API_PORT` wins.
- `health.test.ts`: `/live` includes `commit`.
- Deploy scripts: run locally against the dev stack (not in CI until production exists).
