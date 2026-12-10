# `scripts/wait-for-deploy.ts` and `scripts/smoke-test.ts` (M8)

Plain TypeScript run by Node (type stripping), no dependencies, used by the CI deploy job.

## wait-for-deploy.ts `<live-url> <commit>`
Loop for up to 15 min: `fetch(url)` with a 30 s timeout, read `commit`; equal
→ exit 0. Errors (sleeping instance waking up, old instance) are just "try
again in 10 s". Why poll the commit and not the deploy API? It proves the
**new code is answering on the public route**, with no Render API key.

## smoke-test.ts `<public-url>`
Through Vercel, exactly like a browser:
1. `/` returns the page with `<title>MediSlot</title>`.
2. `/doctors` (a deep link) returns 200 → the SPA fallback works.
3. `/api/health/ready` = 200 → rewrite + Postgres + Redis.
4. `/api/doctors` has doctors → data was seeded.
5. Demo login: cookie has `HttpOnly`, `Secure`, `SameSite=Lax`; `/me` works with it; logout = 204.
Each check prints ok/FAIL; any FAIL → exit 1 → the job is red. Read-only except one demo login.
Checked locally against the Vite dev server + API in production mode: all ok.

*Clinic analogy:* after renovations, someone walks in through the front door,
checks the lights, asks for a doctor list and signs in, before the clinic reopens.
