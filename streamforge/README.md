# StreamForge learning notes

Notes for https://github.com/dev-aabhinav/streamforge. These are for me only:
never copy them into the public project repo.

> Warning: as of 2026-12-10 this Notes repository is **public** on GitHub.
> Make it private (Settings → General → Danger Zone → Change visibility) if
> these notes should stay private.

## Reading order
1. `GLOSSARY.md`: skim once, come back whenever a word is unclear.
2. `milestones/M0-summary.md`: setup and every stack decision.
3. The ADRs in the streamforge repo (`docs/adr/`), then `docs/ARCHITECTURE.md`.
4. `walkthrough/` (mirrors the streamforge repo's paths). M0 order:
   1. `go.mod.md`
   2. `pkg/buildinfo/buildinfo.go.md`, `pkg/buildinfo/buildinfo_test.go.md`
   3. `api/main.go.md` (most Go concepts are introduced here; rewritten in M1, the M0
      version's `server.go`/`server_test.go` content moved to `api/internal/httpapi/`)
   4. `worker/main.go.md`
   5. `deploy/docker-compose.yml.md`, `.env.example.md`, `.gitignore.md`, `Makefile.md`
   6. `.github/workflows/ci.yml.md`
   7. Frontend: `web/package.json.md`, `web/tsconfig.json.md`, `web/next.config.ts.md`,
      `web/eslint.config.mjs.md`, `web/app/globals.css.md`, `web/app/layout.tsx.md`,
      `web/app/page.tsx.md`, `web/.gitignore.md`, `web/go.mod.md`

5. `milestones/M1-summary.md`, then the M1 walkthroughs in this order:
   1. `pkg/store/migrations/00001_init.sql.md` (SQL concepts)
   2. `pkg/store/store.go.md`, `users.go.md`, `sessions.go.md`, `channels.go.md`,
      `invites.go.md` (the concurrency-critical one), `videos.go.md`
   3. `pkg/store/storetest/storetest.go.md`, `pkg/store/store_test.go.md`
   4. `api/internal/auth/password.go.md`, `token.go.md`, `auth_test.go.md`
   5. `api/internal/ratelimit/ratelimit.go.md`, `ratelimit_test.go.md`
   6. `api/internal/httpapi/server.go.md`, `respond.go.md`, `middleware.go.md`,
      `health.go.md`, `validate.go.md`, `auth_handlers.go.md`, `invite_handlers.go.md`,
      `channel_handlers.go.md`, `httpapi_test.go.md`
   7. `api/config.go.md`, `api/config_test.go.md`, `api/main.go.md` (M1 version)
   8. "M1 changes" sections in `web/next.config.ts.md`, `Makefile.md`, `.env.example.md`,
      `.github/workflows/ci.yml.md`, `go.mod.md`

## Coming later
- `INTERVIEW_PREP.md` (M12)
- One `milestones/MX-summary.md` per milestone, each with 10 interview
  questions and 5 teach-back questions.
