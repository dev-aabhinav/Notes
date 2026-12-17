# `server/test/env.test.ts`: tests for configuration validation

## What this file is for

Proves that `loadEnv` accepts good config, fills defaults, and rejects each kind of bad config
with an error naming the bad variable.

## Concepts first used here

### Vitest basics
- `describe('name', () => {...})` groups tests.
- `it('does X', () => {...})` is one test; it fails if any `expect` fails or the function throws.
- `expect(value).toBe(x)` is strict equality (`===`).
- `expect(() => fn()).toThrow(/MONGO_URL/)` passes if calling `fn` throws an error whose message
  matches the regular expression. We pass a **function** (`() => loadEnv(...)`), not
  `loadEnv(...)` directly: otherwise the error would be thrown before `expect` could catch it.

## The tests

| Test | Why it exists |
|---|---|
| coerces `PORT: '5000'` to `5000`, `NODE_ENV` defaults | env vars are strings; proves coercion and defaults |
| PORT missing → 4000 | default path |
| missing `MONGO_URL` | required variable; message must name it so the fix is obvious |
| `postgres://x` | wrong scheme caught at startup, not at first query |
| `PORT: 'abc'` | `NaN` must not slip through |
| `CLIENT_ORIGIN: 'localhost'` | not a URL; would silently break CORS |

The `valid` object is the smallest correct config; each test changes one thing from it, so a
failure points at exactly one rule.

## Updated in M6

Two tests: a `TURN_URLS` entry that is not `stun:`/`turn:`/`turns:` fails validation, and setting
`TURN_URLS` without `TURN_SECRET` (or the reverse) fails. See `m6-tests.md`.
