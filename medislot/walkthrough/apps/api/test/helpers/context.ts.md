# `apps/api/test/global-setup.ts`, `test/helpers/urls.ts`, `test/helpers/context.ts`

How integration tests get a real, clean database.

- **Separate test database**: `medislot` → `medislot_test` (`urls.ts`). Tests
  never touch the database you develop against.
- **`global-setup.ts`** runs once before all API tests: creates the test DB if
  missing (`CREATE DATABASE` can't use `$1` parameters; the name comes from our
  own config, not user input), then runs the real migration runner. So every
  test run also proves the migrations work.
- **`useTestContext()`** wires the real `createApp` to the test DB and Redis,
  and **truncates all tables before each test**, so every test starts empty and
  order doesn't matter.
- `fileParallelism: false` (api `vitest.config.ts`): test files share one
  database and truncate it, so they must run one file at a time. Trade-off:
  slower (~15 s) but deterministic. Alternative for later: one database or
  schema per worker.
