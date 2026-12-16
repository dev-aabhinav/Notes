# `server/vitest.config.ts`: test runner settings

- `environment: 'node'`: tests run in plain Node (no fake browser DOM).
- `include: ['test/**/*.test.ts']`: which files are tests.
- `fileParallelism: true`: files run in parallel worker processes. Safe because each file uses its
  own database (`test/helpers/db.ts`).
- `testTimeout: 10_000`: a test fails after 10 s instead of the default 5 s; database and socket
  tests can be slower on CI machines. A hung test still fails, just not falsely early.
