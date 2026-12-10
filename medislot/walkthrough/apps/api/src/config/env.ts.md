# `apps/api/src/config/env.ts`

## Purpose
Reads every setting the API needs from environment variables, validates them
with Zod, and returns a typed `Env` object. The only file allowed to touch
`process.env`.

**Clinic analogy:** checking the clinic's opening checklist before opening:
"phone number of the lab: written down? looks like a phone number?" If not,
don't open.

## Concepts
- **Environment variables**: settings given to a process from outside (shell,
  `.env`, hosting dashboard). Same code, different config per environment;
  secrets stay out of the code.
- **Zod schema**: a description of valid data that can check real data at runtime.

## Block by block

```ts
API_PORT: z.coerce.number().int().min(1).max(65535).default(4000),
```
Env vars are **always strings**. `z.coerce.number()` runs `Number("4000")`.
Then `.int()` rejects `3.5`, `.min/.max` reject `0` and `70000`, and `abc`
becomes `NaN` which fails `number()`. `.default(4000)` applies only if the
variable is missing.

```ts
DATABASE_URL: z.url({ protocol: /^postgres(ql)?$/ }),
REDIS_URL: z.url({ protocol: /^rediss?$/ }),
```
Must be a URL with the right scheme. `rediss://` (two s) = Redis over TLS,
which Upstash requires in production. Catches pasting the Redis URL into the
DB variable.

```ts
export function loadEnv(source: NodeJS.ProcessEnv = process.env): Env
```
The parameter defaults to the real environment, but tests pass a plain object.
Tests therefore never read or modify the machine's real environment.

```ts
const result = envSchema.safeParse(source);
if (!result.success) { ... throw new Error(`Invalid environment configuration:\n${problems}`) }
```
`safeParse` returns success/failure instead of throwing, so we can format
**all** problems at once ("API_PORT: too big; DATABASE_URL: required"), not
just the first.

The final mapping (`API_PORT` → `apiPort`) gives the rest of the code nice
camelCase names and hides the env-var naming.

## Edge cases (all tested)
Missing optional → default; `"8080"` → 8080; `abc`, `0`, `70000`, `3.5`
rejected; missing `DATABASE_URL` rejected and named in the message; `mysql://`
rejected.

## Related tests
`apps/api/test/env.test.ts` (8 cases including the `it.each` table).

## What breaks if you remove…
| Line | Effect |
|---|---|
| `z.coerce` | `"4000"` (string) fails `number()`; every config would be rejected |
| protocol check | A Redis URL in `DATABASE_URL` passes and fails later, confusingly |
| throwing on failure | App starts with `undefined` config and crashes on first query |

## M2 change
`SLOT_HORIZON_DAYS` (1–90, default 14) → `env.slotHorizonDays`: how far ahead
slots are generated.

## M3 change
`BOOKING_STRATEGY` (pessimistic | optimistic | constraint | serializable,
default `optimistic`, ADR 0015) → `env.bookingStrategy`.

## M5
`TRUST_PROXY_HOPS` (0), `AVAILABILITY_CACHE` (on/off kill switch), `AVAILABILITY_CACHE_TTL` (30).

## M7 additions
| Variable | Default | Why |
| --- | --- | --- |
| `SEARCH_CACHE_TTL` | 5 (0–300) | seconds a doctor search answer is reused; 0 = off |
| `DB_POOL_MAX` | 10 (1–100) | connections per API process; with cluster mode total = N × this |
| `RATE_LIMITS` | on | `off` only for local load tests (k6 logs in from one IP). A Zod `.refine` **refuses `off` when `NODE_ENV=production`** — the switch can't leak to the live site. |
`WEB_CONCURRENCY` is read by `cluster.ts`, not here (the primary doesn't load the rest of the config).

## M8 change: `PORT`
Render tells the container which port to use in `PORT`. `loadEnv` now uses
`API_PORT ?? PORT` (API_PORT wins). Tested.
