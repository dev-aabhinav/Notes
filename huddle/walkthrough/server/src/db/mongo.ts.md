# `server/src/db/mongo.ts`: the MongoDB connection

## What this file is for

Opens, checks and closes the single shared MongoDB connection pool.

**Hostel analogy.** The office has a phone line to the records room (MongoDB). Dialling and
introducing yourself takes time, so the office keeps a few lines permanently open (a pool) and any
clerk picks up a free one, rather than dialling for every form.

## Concepts first used here

### Mongoose and connection pools
Mongoose is an ODM: it maps JavaScript objects to MongoDB documents, adds schemas and validation.
`mongoose.connect(url)` opens a **pool** of TCP connections (default up to 100). Every model query
borrows a connection and returns it. Connecting per request would repeat the TCP + TLS +
authentication handshake each time: slow, and it can exhaust Atlas's connection limit.

### readyState
`mongoose.connection.readyState`: `0` disconnected, `1` connected, `2` connecting, `3` disconnecting.

## Block by block

```ts
mongoose.set('strictQuery', true);
```
With strict queries, a filter on a field not in the schema is removed before the query is sent.
This limits what a crafted query can probe. It matters more from M1, when user input reaches queries.

```ts
return mongoose.connect(url, { serverSelectionTimeoutMS: 5_000 });
```
"Server selection" is the driver finding a usable MongoDB server. The default wait is 30 s; we lower
it to 5 s so a wrong URL or a down database fails quickly at startup and in tests.

```ts
export async function disconnectMongo() { await mongoose.disconnect(); }
```
Closes all pooled connections. Needed on shutdown and after tests; open sockets would otherwise
keep the Node process (and the test worker) alive.

```ts
export async function pingMongo(): Promise<boolean> {
  const db = mongoose.connection.db;
  if (mongoose.connection.readyState !== 1 || !db) return false;
  try { await db.admin().ping(); return true; } catch { return false; }
}
```

- First the cheap check: if Mongoose itself says "not connected", answer `false` immediately.
- `mongoose.connection.db` is `undefined` before connecting; TypeScript forces us to handle that (`!db`).
- Then a real round trip: `ping` is the lightest command MongoDB has. `readyState` can still say `1`
  for a few seconds after the database became unreachable (the driver hasn't noticed yet); the ping proves it right now.
- `catch` without a variable (`catch {`) is valid modern JS when we don't need the error.
- It returns `false` instead of throwing, because "database down" is an expected answer for a
  health check, not an exception.

## Tests

- Connected → readiness 200: `health.test.ts`.
- Disconnected → readiness 503: `health.test.ts` "readiness when MongoDB is unreachable".

## What would break if we removed…

| Part | Effect |
|---|---|
| `serverSelectionTimeoutMS` | bad URL hangs 30 s before failing; slow CI failures |
| the `readyState` check | `mongoose.connection.db` may be undefined → crash instead of `false` |
| `try/catch` in ping | a down DB makes the readiness route throw → 500 instead of a clear 503 |
