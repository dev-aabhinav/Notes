# `vitest.config.ts` (root) and each workspace's `vitest.config.ts`

**Vitest** is the test runner (ADR 0009). The root config lists the
workspaces as **projects**: `npm test` at the root runs all of them in one go,
each with its own settings (e.g. the API and worker allow 10 s per test
because integration tests talk to real Postgres/Redis on slow CI machines).

Test file locations: `apps/api/test`, `apps/worker/test` (backend), next to the
source for `apps/web/src` and `packages/shared/src`.

M0 result: 6 test files, 23 tests, all passing locally and in CI.
