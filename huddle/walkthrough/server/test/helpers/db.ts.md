# `server/test/helpers/db.ts`: a throwaway database per test file

## What this file is for

Gives each test file its own empty MongoDB database and deletes it afterwards.

**Hostel analogy.** Each exam hall gets its own fresh blank answer sheets, which are shredded after
the exam, so no student ever sees another hall's answers.

## Why a real database and not mocks

A mock (a fake `User.find` that returns canned data) only tests that our code calls the fake the way
we assumed. Real bugs hide in what MongoDB actually does: unique index violations, TTL behaviour,
query operators, sort order. Running against the real engine catches those. Cost: Docker must be
running (locally `docker compose up -d mongo`, in CI a service container).

## Block by block

```ts
const BASE_URL = process.env.MONGO_URL_TEST ?? 'mongodb://localhost:27017';
```
`??` (nullish coalescing) uses the right side only if the left is `null`/`undefined`. CI sets
`MONGO_URL_TEST`; locally the default points at the Docker Compose MongoDB.

```ts
export async function connectTestDb() {
  const dbName = `huddle_test_${randomUUID().slice(0, 8)}`;
  await connectMongo(`${BASE_URL}/${dbName}`);
}
```
Vitest runs test files in **parallel worker processes**. A random database name per file means two
files never touch the same data, with no locking or cleanup races. 8 hex characters = 4 billion
possibilities, enough to never collide here.

```ts
export async function dropTestDb() {
  await mongoose.connection.dropDatabase();
  await disconnectMongo();
}
```
Deletes the whole test database (fast, and leaves nothing behind), then closes the pool so the
worker process can exit.

## What would break if we…

| Change | Effect |
|---|---|
| used one shared test database | parallel files delete or read each other's data, giving random ("flaky") failures |
| skipped `dropTestDb` | hundreds of leftover `huddle_test_*` databases pile up locally |
| skipped `disconnectMongo` | the test run hangs at the end, waiting for open sockets |
