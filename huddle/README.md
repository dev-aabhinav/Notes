# Huddle: learning notes (private)

Code: https://github.com/dev-aabhinav/huddle (public). These notes are private and never go in the code repo.

Rule: every number I quote must come from a benchmark saved in the code repo's `bench/results/`.
If it hasn't been measured, say **"not measured yet"**.

## The hostel analogy (used everywhere)

| Huddle part | Hostel |
|---|---|
| REST API | the hostel office: you submit a form and wait for a reply |
| Socket.IO | an intercom line kept open between rooms |
| Presence | the "in room / out" board at the entrance |
| JWT access token | your hostel ID card, checked at the gate |
| Refresh token | renewing the ID card at the office |
| WebRTC | two friends talking directly through their windows once the warden told them which window to look at |
| Signaling server | the warden passing the "which window" notes |
| STUN | asking someone outside what your window looks like from the road |
| TURN | passing notes through the warden when the windows face away from each other |
| Redis adapter | the intercoms of two hostel blocks connected, so a call reaches a friend in the other block |
| MongoDB | the records room |
| Middleware | the row of desks every form passes through |

## Reading order

1. [`milestones/M0-summary.md`](milestones/M0-summary.md): what exists and why, plus interview and teach-back questions.
2. Code repo `docs/adr/`: read the ADRs; each ends with "how I would explain this in an interview".
3. Code repo `docs/ARCHITECTURE.md`: the big picture with diagrams.
4. Walkthroughs, in request order:
   1. [`walkthrough/server/src/server.ts.md`](walkthrough/server/src/server.ts.md): process start (event loop, async/await, signals)
   2. [`walkthrough/server/src/config/env.ts.md`](walkthrough/server/src/config/env.ts.md): validated config (Zod)
   3. [`walkthrough/server/src/db/mongo.ts.md`](walkthrough/server/src/db/mongo.ts.md): connection pool
   4. [`walkthrough/server/src/app.ts.md`](walkthrough/server/src/app.ts.md): middleware pipeline, CORS
   5. [`walkthrough/server/src/routes/health.ts.md`](walkthrough/server/src/routes/health.ts.md): liveness vs readiness
   6. [`walkthrough/server/src/middleware/errors.ts.md`](walkthrough/server/src/middleware/errors.ts.md): 404 + error handler
   7. Tests: [`helpers/db.ts`](walkthrough/server/test/helpers/db.ts.md), [`env.test.ts`](walkthrough/server/test/env.test.ts.md), [`health.test.ts`](walkthrough/server/test/health.test.ts.md)
   8. Client: [`main.tsx`](walkthrough/client/src/main.tsx.md), [`App.tsx`](walkthrough/client/src/App.tsx.md), [`vite.config.ts`](walkthrough/client/vite.config.ts.md), [`App.test.tsx`](walkthrough/client/src/App.test.tsx.md)
   9. Tooling: [`package.json`](walkthrough/package.json.md), [`docker-compose.yml`](walkthrough/docker-compose.yml.md), [`ci.yml`](walkthrough/.github/workflows/ci.yml.md), [`eslint.config.js`](walkthrough/eslint.config.js.md), [small config files](walkthrough/gitignore-and-editor-config.md)
5. [`GLOSSARY.md`](GLOSSARY.md): look up any term.
6. [`INTERVIEW_PREP.md`](INTERVIEW_PREP.md): grows each milestone; finished in M9.

## Folder map

| Path | Contents |
|---|---|
| `walkthrough/<path>.md` | one file per source file in the code repo, same path |
| `milestones/MX-summary.md` | per-milestone summary, 10 interview Q&As, 5 teach-back questions |
| `GLOSSARY.md` | every term, analogy first |
| `INTERVIEW_PREP.md` | story, pitches, demo script, top questions, resume bullets |
