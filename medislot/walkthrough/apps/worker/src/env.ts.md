# `apps/worker/src/env.ts`

Zod-validated worker config, same pattern as the API's `config/env.ts`:
`DATABASE_URL`, `REDIS_URL` (URL with protocol check), `DEFAULT_TIMEZONE`,
`SLOT_HORIZON_DAYS` (coerced number 1–90), optional `MAILPIT_URL`,
`EMAIL_FROM` (valid email). Fails at startup with a readable list, instead of
on the first job. `source` parameter so tests can pass a plain object.
