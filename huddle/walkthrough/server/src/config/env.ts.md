# `server/src/config/env.ts`: validated configuration

## What this file is for

Reads environment variables once, checks them against a schema, and returns a typed config object.
If anything is wrong, it throws one clear error listing every problem.

**Hostel analogy.** Before the office opens, the caretaker checks the key cabinet: is every key
there and the right shape? If the main-gate key is missing, the office doesn't open half-way and
lock students out at noon; it doesn't open at all, and a note says which key is missing.

## Concepts first used here

### Environment variables
Key/value strings given to a process by its environment (your shell, Docker, Render's dashboard).
We put configuration and **secrets** here instead of in code, so the same code runs in dev, CI and
production with different values, and secrets never enter git (the `.env` file is git-ignored;
only `.env.example`, with fake values, is committed). Node reads them via `process.env`, and
**every value is a string** (or `undefined`).

### Zod schema
A runtime description of what valid data looks like. `schema.safeParse(x)` returns
`{ success: true, data }` or `{ success: false, error }`. TypeScript types are erased when compiled,
so they cannot check data arriving at runtime; Zod can, and it can also generate the TypeScript type.

## Block by block

```ts
const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
```
Only these three values are allowed; if unset, `development`. A typo like `prod` is rejected rather
than silently treated as "not production".

```ts
  PORT: z.coerce.number().int().min(1).max(65535).default(4000),
```
`z.coerce.number()` runs `Number(value)` first, because env vars are strings: `"4000"` → `4000`,
`"abc"` → `NaN` → rejected. `.int().min(1).max(65535)` are the valid TCP port numbers.

```ts
  MONGO_URL: z.string().startsWith('mongodb', 'MONGO_URL must be ...'),
```
Required (no default): there is no safe default for production data. `startsWith('mongodb')`
accepts both `mongodb://` (local) and `mongodb+srv://` (Atlas). The second argument is the error message.

```ts
  CLIENT_ORIGIN: z.url(),
```
Must be a full URL (`http://localhost:5173`). Used for CORS; a bare `localhost` would produce a CORS
header no browser matches, a confusing bug, so we reject it at startup.

```ts
export type Env = z.infer<typeof envSchema>;
```
Derives the TypeScript type from the schema: `{ NODE_ENV: 'development'|'test'|'production'; PORT: number; MONGO_URL: string; CLIENT_ORIGIN: string }`.
The shape is written once; the schema and the type can never disagree.

```ts
export function loadEnv(source: NodeJS.ProcessEnv = process.env): Env {
  const result = envSchema.safeParse(source);
  if (!result.success) {
    throw new Error(`Invalid environment configuration:\n${z.prettifyError(result.error)}`);
  }
  return result.data;
}
```

- The `source` parameter with a default is what makes this testable: tests pass a plain object
  instead of mutating the real `process.env` (which would leak between tests).
- `safeParse` (not `parse`) so we control the error message; `z.prettifyError` lists **all**
  problems at once (fix everything in one go, not one per restart).
- `result.data` contains coerced and defaulted values, and unknown keys (every other env var like
  `PATH`) are stripped, so the config object holds only what we declared.

## Edge cases and tests (`test/env.test.ts`)

| Case | Test |
|---|---|
| defaults + coercion (`PORT: '5000'` → 5000) | "applies defaults and coerces PORT" |
| PORT missing → 4000 | "defaults PORT to 4000" |
| MONGO_URL missing / wrong scheme | two tests, error names `MONGO_URL` |
| non-numeric PORT | "rejects a non-numeric PORT" |
| CLIENT_ORIGIN not a URL | "rejects a CLIENT_ORIGIN that is not a URL" |

## What would break if we removed…

| Part | Effect |
|---|---|
| `z.coerce` on PORT | `"4000"` is a string, so validation fails and the server never starts |
| the throw on failure | the server would start with `undefined` config and fail later, far from the cause |
| `source` parameter | tests would have to mutate the global `process.env` |

---

## Updated in M1

New variables:

| Variable | Rule | Why |
|---|---|---|
| `LOG_LEVEL` | enum, default `info` | `silent` in tests |
| `JWT_ACCESS_SECRET` | ≥ 32 chars | signs JWTs; short secrets can be brute-forced offline from one captured token |
| `CODE_HASH_SECRET` | ≥ 32 chars | HMAC key for email codes |
| `EMAIL_PROVIDER` | `console` \| `brevo`, default console | |
| `EMAIL_FROM` | email, default `no-reply@huddle.local` | sender address |
| `BREVO_API_KEY` | optional | required only for brevo |

**`.superRefine((env, ctx) => ...)`** adds rules involving several variables, each reported with a
`path` so the error names the right variable:

1. `EMAIL_PROVIDER=brevo` requires `BREVO_API_KEY`.
2. `NODE_ENV=production` forbids `EMAIL_PROVIDER=console` (codes would land in production logs).
3. The two secrets must differ: **one secret per purpose**, so leaking one doesn't compromise the other.

Tests added to `env.test.ts` for each rule (10 tests total).

---

## Updated in M2: Cloudinary variables and blank values

```ts
const optionalValue = z.preprocess((v) => (v === '' ? undefined : v), z.string().min(1).optional());
...
BREVO_API_KEY: optionalValue,
CLOUDINARY_CLOUD_NAME: optionalValue, CLOUDINARY_API_KEY: optionalValue, CLOUDINARY_API_SECRET: optionalValue,
```

### `z.preprocess`
Runs a function on the raw value **before** validation. Here: turn `""` into `undefined`. Why:
`.env.example` has lines like `CLOUDINARY_API_KEY=`, which Node reads as an empty string, not
"missing". Without this, copying the example file made the server refuse to start. (Found while
documenting M2; now tested.)

### New `superRefine` rules
- All three Cloudinary variables, or none. Two out of three is a configuration mistake: fail fast
  with "Set all three CLOUDINARY_* variables, or none of them".
- In production, they are required (a live site without uploads is broken, not "optional").

## Updated in M6: STUN and TURN settings

- **`STUN_URLS`**: comma-separated, default Cloudflare's and Google's free STUN servers, turned
  into an array by `splitUrls` (trims, drops empties).
- **`TURN_URLS`**, **`TURN_SECRET`** (≥ 32 characters if set), **`TURN_TTL_SECONDS`** (60–86,400,
  default 3,600).
- `superRefine` rejects any URL that isn't `stun:`, `turn:` or `turns:` (a typo like `http://`
  would otherwise only show up as calls that silently never relay), and requires both TURN
  variables or neither: half a TURN setup is always a mistake, better caught at startup.
- What would break if removed: a misconfigured TURN server would be discovered by users whose
  calls fail on strict networks, not by the deploy failing.

## Updated in M7
`REDIS_URL` is optional and must start with `redis://` or `rediss://` (the second one is TLS, which
hosted Redis uses). Empty means single-instance mode. A misplaced comment about "one secret per
purpose" was moved back above the check it describes.

## Updated in M8: hosting settings

- `CLOUDFLARE_TURN_KEY_ID`, `CLOUDFLARE_TURN_API_TOKEN` (optional). Two new `superRefine` rules:
  - both or neither ("Set both … or neither") — half a pair is always a mistake;
  - not together with `TURN_URLS` ("Choose one TURN setup") — two sources would be ambiguous.
- `TRUST_PROXY_HOPS`: `z.coerce.number().int().min(0).max(5).default(1)`.
  - **What it means:** how many proxies sit between the internet and our app, each adding the
    caller's IP to the `X-Forwarded-For` header (`XFF: client, proxy1, proxy2`).
  - Express reads XFF **from the right**, skipping this many trusted hops, to find the real client.
  - Too low → every user looks like the proxy (one shared rate-limit budget).
  - Too high → a client can write a fake IP at the left of XFF and Express believes it
    (a fresh login-attempt budget per request).
  - Max 5 is a sanity cap; nothing real has 5 proxies.
- Hostel analogy: letters pass through gate guard(s), each writing "received from X" on the
  envelope. Trust exactly as many notes as there are real guards; anything further left was
  written by the sender and could be a lie.

Tests (`env.test.ts`): Cloudflare pair and exclusivity; `TRUST_PROXY_HOPS` defaults to 1, accepts 2, rejects 9.
