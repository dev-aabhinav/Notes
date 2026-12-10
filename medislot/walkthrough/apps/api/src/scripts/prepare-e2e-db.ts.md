# `apps/api/src/scripts/prepare-e2e-db.ts`

Run by Playwright before starting the e2e API.
- Refuses unless the database name ends in `_e2e` (it **wipes** data: guard against pointing it at dev or production).
- Creates the database if missing (connects to `postgres`; the name is checked and quoted).
- Migrates and runs the normal `seed` (TRUNCATE + fake data): every run starts identical.
- Empties the e2e **Redis** database with `FLUSHDB`, refusing database 0.
  Why: rate-limit counters (20 logins / 15 min per IP) survived between runs and made the second run fail.
