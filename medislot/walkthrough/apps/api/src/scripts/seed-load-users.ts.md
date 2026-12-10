# `apps/api/src/scripts/seed-load-users.ts` (M7)

## Purpose
`npm run loadtest:users -- 500` creates load-test patients
`loadtest.k6.1..N@example.com` (password `load-test-password`) so k6 can log in
and book like real browsers would, through the real HTTP API.

## Details
- **Refuses** when `NODE_ENV=production`: these must never exist on the demo site.
- Hashes the password **once** with scrypt and reuses the hash for all N (scrypt
  is slow on purpose; 500 hashes would take ~minutes, and these are throwaway accounts).
- `ON CONFLICT (email) DO NOTHING`: run it again safely.
- Different from the Lab's load-test patients (M6), which can't log in at all:
  k6 goes through login, sessions, idempotency and rate limiting, the Lab skips them.

*Clinic analogy:* stand-in actors with real appointment cards, used only during the fire drill.
