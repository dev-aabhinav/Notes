# `apps/web/playwright.config.ts`

## Purpose
Configures the **browser end-to-end tests**: a real Chromium clicks through the
real app (Vite → API → Postgres + Redis). Run `npm run e2e`.

## Key settings
- Own data: database `<name>_e2e` (from `DATABASE_URL` + `_e2e`) and **Redis
  database 1**, so tests never disturb development data.
- `webServer` (Playwright starts and stops these):
  1. `prepare-e2e-db.ts` (create, migrate, re-seed DB; empty Redis db 1) then the API on **4100**, ready when `/api/health/ready` answers;
  2. Vite on **5174** with `API_PROXY_TARGET=http://localhost:4100`.
- `workers: 1`: the tests share one seeded database; in parallel they'd take each other's slots.
- Projects: **desktop** (Desktop Chrome) and **mobile** (Pixel 7 emulation, only `mobile.spec.ts`).
- `retries: 1` on CI only; `trace: 'retain-on-failure'` (CI uploads them as an artifact).
- `PW_CHROMIUM_PATH` (optional): use an already-installed Chromium (needed in
  containers where `playwright install` isn't possible). CI instead runs
  `npx playwright install --with-deps chromium`.
