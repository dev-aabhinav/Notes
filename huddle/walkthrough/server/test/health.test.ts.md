# `server/test/health.test.ts`: HTTP tests for the health routes

## What this file is for

Sends real HTTP requests (in memory) to the real Express app connected to a real MongoDB, and checks
the responses, including the "database is down" case.

## Concepts first used here

### Supertest
`request(app).get('/api/health')` starts the app on a temporary internal port, sends the request,
and returns the response with `status`, `headers` and parsed `body`. No fixed port means test files
can run in parallel. This is why `createApp()` doesn't call `listen()` itself.

### Lifecycle hooks
`beforeAll(fn)` runs once before the tests in its `describe`; `afterAll(fn)` once after. Here they
connect to and drop the per-file test database.

## Block by block

```ts
const app = createApp({ CLIENT_ORIGIN: 'http://localhost:5173' });
```
Only `CLIENT_ORIGIN` is needed (`Pick<Env, 'CLIENT_ORIGIN'>`); no fake DB URL needed.

- **Liveness:** 200, `status: 'ok'`, uptime is a number.
- **Readiness (up):** `toEqual` compares the whole object deeply, so an unexpected extra or missing
  field fails the test.
- **Headers:** sends an `Origin` header the way a browser would, and checks helmet's `nosniff` and
  the CORS `access-control-allow-origin` header. Header names are lowercase in Node.
- **404:** unknown route returns our JSON error code.

```ts
describe('readiness when MongoDB is unreachable', () => {
  it('GET /api/health/ready returns 503', async () => {
    await disconnectMongo();
    ...
```
By the time this block runs, the first block's `afterAll` has dropped the DB and disconnected. We
call `disconnectMongo()` again to be explicit (it is safe when already disconnected). With no
connection, `pingMongo` returns `false` and the route must answer 503. This simulates "database
down" without stopping Docker.

## What these tests do NOT cover (yet)

- The 500 error path (no route can fail in M0; added in M1).
- `server.ts` startup/shutdown wiring (verified manually in M0; container-level checks in M8).
