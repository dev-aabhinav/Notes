# M7 tests (252 Vitest tests in total)

- `env.test.ts`: rate limits on by default, `RATE_LIMITS=off` accepted locally, **refused in production**.
- `lab.test.ts`: "one run per slot across API processes": takes the advisory
  lock on a separate connection (pretending to be another process), then a lab run gets `LAB_BUSY`; after unlock it runs.
- `search-cache.test.ts` (4): same filters in a different order hit one entry;
  entry expires after the TTL; Redis down → falls back to the query; route says `X-Cache: MISS` then `HIT`.
- k6 scripts are not in CI (they need minutes and a quiet machine); their
  correctness check is the `holds_won == 1` threshold plus the SQL verification after each run.
