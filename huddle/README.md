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

1. Milestone summaries, in order: [`M0`](milestones/M0-summary.md), [`M1`](milestones/M1-summary.md), [`M2`](milestones/M2-summary.md), [`M3`](milestones/M3-summary.md). Each has what/why, interview Q&As and teach-back questions.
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
   9. **M1 auth**, in request order: [`schemas/auth.ts`](walkthrough/server/src/schemas/auth.ts.md) →
      [`routes/auth.ts`](walkthrough/server/src/routes/auth.ts.md) →
      [`middleware/requireAuth.ts`](walkthrough/server/src/middleware/requireAuth.ts.md),
      [`rateLimits.ts`](walkthrough/server/src/middleware/rateLimits.ts.md),
      [`checkOrigin.ts`](walkthrough/server/src/middleware/checkOrigin.ts.md) →
      [`services/auth.ts`](walkthrough/server/src/services/auth.ts.md) →
      [`services/tokens.ts`](walkthrough/server/src/services/tokens.ts.md) (most important),
      [`services/codes.ts`](walkthrough/server/src/services/codes.ts.md),
      [`services/password.ts`](walkthrough/server/src/services/password.ts.md),
      [`services/email`](walkthrough/server/src/services/email.md) →
      models ([`User`](walkthrough/server/src/models/User.ts.md), [`RefreshToken`](walkthrough/server/src/models/RefreshToken.ts.md),
      [`VerificationCode`](walkthrough/server/src/models/VerificationCode.ts.md)) →
      [`lib/crypto.ts`](walkthrough/server/src/lib/crypto.ts.md), [`lib/errors.ts`](walkthrough/server/src/lib/errors.ts.md),
      [`lib/logger.ts`](walkthrough/server/src/lib/logger.ts.md), [`middleware/errors.ts`](walkthrough/server/src/middleware/errors.ts.md),
      [`types/express.d.ts`](walkthrough/server/src/types/express.d.ts.md) →
      tests: [`helpers/app.ts`](walkthrough/server/test/helpers/app.ts.md), [`auth-tests.md`](walkthrough/server/test/auth-tests.md)
   10. **M2 profiles, friends, media**, in request order: [`routes/users.ts`](walkthrough/server/src/routes/users.ts.md),
       [`routes/friends.ts`](walkthrough/server/src/routes/friends.ts.md) →
       [`schemas/users.ts`](walkthrough/server/src/schemas/users.ts.md) →
       [`middleware/upload.ts`](walkthrough/server/src/middleware/upload.ts.md) →
       [`services/users.ts`](walkthrough/server/src/services/users.ts.md),
       [`services/friends.ts`](walkthrough/server/src/services/friends.ts.md) (most important),
       [`services/media`](walkthrough/server/src/services/media.md) →
       models ([`User` (M2 section)](walkthrough/server/src/models/User.ts.md), [`FriendRequest`](walkthrough/server/src/models/FriendRequest.ts.md)) →
       [`lib/cursor.ts`](walkthrough/server/src/lib/cursor.ts.md), [`lib/imageType.ts`](walkthrough/server/src/lib/imageType.ts.md),
       [`lib/regex.ts`](walkthrough/server/src/lib/regex.ts.md) →
       "Updated in M2" sections of `app.ts`, `server.ts`, `env.ts`, `services/auth.ts`, `rateLimits.ts`, `errors.ts`, `helpers/app.ts` →
       tests: [`helpers/fakeMedia.ts`](walkthrough/server/test/helpers/fakeMedia.ts.md), [`m2-tests.md`](walkthrough/server/test/m2-tests.md)
   11. **M3 feed and stories**: [`routes/posts.ts`](walkthrough/server/src/routes/posts.ts.md),
       [`routes/stories.ts`](walkthrough/server/src/routes/stories.ts.md) →
       [`schemas/posts.ts`](walkthrough/server/src/schemas/posts.ts.md) →
       [`services/posts.ts`](walkthrough/server/src/services/posts.ts.md) (most important),
       [`services/stories.ts`](walkthrough/server/src/services/stories.ts.md),
       [`services/cleanup.ts`](walkthrough/server/src/services/cleanup.ts.md) →
       models ([`Post`](walkthrough/server/src/models/Post.ts.md), [`Like`](walkthrough/server/src/models/Like.ts.md),
       [`Comment`](walkthrough/server/src/models/Comment.ts.md), [`Story`](walkthrough/server/src/models/Story.ts.md)) →
       [`lib/timeCursor.ts`](walkthrough/server/src/lib/timeCursor.ts.md) →
       "Updated in M3" sections of `upload.ts`, `errors.ts`, `services/media.md`, `routes/users.ts`, `app.ts`, `server.ts`, `services/auth.ts`, `ci.yml` →
       [`bench/feed-query-plan.mts`](walkthrough/bench/feed-query-plan.mts.md) →
       tests: [`helpers/social.ts`](walkthrough/server/test/helpers/social.ts.md), [`m3-tests.md`](walkthrough/server/test/m3-tests.md)
   12. Tooling: [`package.json`](walkthrough/package.json.md), [`docker-compose.yml`](walkthrough/docker-compose.yml.md), [`ci.yml`](walkthrough/.github/workflows/ci.yml.md), [`eslint.config.js`](walkthrough/eslint.config.js.md), [small config files](walkthrough/gitignore-and-editor-config.md)
5. [`GLOSSARY.md`](GLOSSARY.md): look up any term.
6. [`INTERVIEW_PREP.md`](INTERVIEW_PREP.md): grows each milestone; finished in M9.

## Folder map

| Path | Contents |
|---|---|
| `walkthrough/<path>.md` | one file per source file in the code repo, same path |
| `milestones/MX-summary.md` | per-milestone summary, 10 interview Q&As, 5 teach-back questions |
| `GLOSSARY.md` | every term, analogy first |
| `INTERVIEW_PREP.md` | story, pitches, demo script, top questions, resume bullets |
