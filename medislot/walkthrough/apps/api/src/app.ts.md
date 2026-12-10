# `apps/api/src/app.ts`

## Purpose
Builds the Express application: middleware, routes, the 404 handler and the
error handler. It does **not** start listening on a port; `server.ts` does that.

**Clinic analogy:** `app.ts` is the reception desk's rulebook: who goes to which
counter, what to say if nobody handles you, what to do when something goes
wrong. `server.ts` is unlocking the front door.

## Where it fits
`server.ts` → `createApp({ checks })` → returns an Express app → wrapped by
`http.createServer` and started. Tests call `createApp` directly with fake checks.

## Block by block

```ts
export type AppDependencies = { checks: DependencyChecks };
export function createApp(deps: AppDependencies): Express {
```
**Dependency injection:** the app does not open its own database connection; it
is *given* the things it needs. That is what lets tests pass in
`() => Promise.reject(...)` to simulate "database is down" in 1 ms, without a
database. In M1 `deps` grows to include the Kysely `db` and Redis client.

```ts
app.disable('x-powered-by');
```
Express adds `X-Powered-By: Express` to every response by default. Removing it
hides our stack from automated scanners. Small, free hardening. Test: "does not
reveal the framework".

```ts
app.use(express.json({ limit: '100kb' }));
```
**Middleware** = a function every request passes through before reaching a
route. This one reads the request body and turns JSON text into `req.body`.
The 100 kb limit rejects huge bodies (413) before they eat memory.

```ts
app.use('/api/health', healthRouter(deps.checks));
```
Mounts the health routes under `/api/health`, so the router's `/live`
becomes `/api/health/live`. Every API path starts with `/api` so the frontend
host can forward exactly `/api/*` to the backend.

```ts
app.use((_req, res) => { res.status(404).json(...) });
```
Express tries handlers **in the order they were added**. If no route matched,
the request falls through to this one. Without it, Express sends an HTML
"Cannot GET" page, and the frontend would try to parse HTML as JSON.

```ts
const errorHandler: ErrorRequestHandler = (err, _req, res, _next) => { ... }
```
Express knows this is an error handler because it has **4 parameters**. Remove
`_next` and Express treats it as a normal middleware, and errors are no longer
caught here. The `_` prefix tells ESLint "unused on purpose".
**Express 5 feature:** if an `async` route throws or its promise rejects,
Express 5 forwards the error here automatically. In Express 4 you needed
`try/catch` + `next(err)` in every route.
We log the real error on the server but send a generic message: stack traces
and SQL errors must never reach a client (they leak internals).

## Edge cases
- Unknown route → JSON 404 (tested).
- Body over 100 kb → 413 from `express.json`.
- Invalid JSON body → `400 INVALID_JSON` (fixed in M1; it was a 500 in M0).

## Related tests
`apps/api/test/health.test.ts`: 404 shape, missing `x-powered-by`, and every
health case (via `createApp` with fakes).

## What breaks if you remove…
| Line | Effect |
|---|---|
| 404 handler | Unknown routes return Express's HTML page |
| error handler | Errors return Express's default HTML 500, possibly with stack traces in development |
| `deps` injection (open DB inside) | Tests need a real DB for everything; can't simulate failures |

## M1 changes
- `AppDependencies` now also has `db` (Kysely), `sessions` (Redis session
  store) and `secureCookies` (true in production).
- `app.use(cookieParser())`: fills `req.cookies` from the `Cookie` header.
- Order matters: `/api/health` is mounted **before** `loadUser`, so the
  platform's frequent health checks never touch Redis sessions or the users
  table. Then `loadUser` for all other `/api` routes, then `/api/auth`,
  `/api/doctor`, `/api/admin`.
- Error handler now maps: `HttpError` → its status/code/message/details;
  `entity.parse.failed` (bad JSON from `express.json`) → 400 `INVALID_JSON`;
  `entity.too.large` → 413; everything else → logged + generic 500.
- New test: malformed JSON → 400, not 500.

## M2 changes
- New dependency `slotHorizonDays`, used by doctor routes when rebuilding slots.
- Routers: `/api/doctor` → `doctor.ts`, `/api/admin` → `admin.ts`, and the
  public `catalogRouter` mounted at `/api` **after** the role-specific routers
  (`/api/clinics`, `/api/specialties`, `/api/doctors…`).

## M3 changes
- New dependency `bookingStrategy` (from `BOOKING_STRATEGY`, default `optimistic`).
- `/api/bookings` → `bookingsRouter`.

## M4 changes
New dependencies `jobs` (JobProducer) and `queues` (for admin failed jobs;
null in tests), and `/api/waitlist`.

## M5
New deps: `cache`, `rateLimiter`, `rateLimits`, `trustProxyHops`
(`app.set('trust proxy', n)` only when > 0).

## M6
Mounts `/api/lab` (`labRouter`) with `labPoolSize` (default 10, reported in the Lab's start event).

## M7 change
New optional dep `searchCache` (defaults to the no-op cache, so tests don't need Redis for it), passed to the catalog router.
