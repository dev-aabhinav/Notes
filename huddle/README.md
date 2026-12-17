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

1. Milestone summaries, in order: [`M0`](milestones/M0-summary.md), [`M1`](milestones/M1-summary.md), [`M2`](milestones/M2-summary.md), [`M3`](milestones/M3-summary.md), [`M4`](milestones/M4-summary.md), [`M5`](milestones/M5-summary.md), [`M6`](milestones/M6-summary.md), [`M7`](milestones/M7-summary.md). Each has what/why, interview Q&As and teach-back questions.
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
   12. **M4 web app**, in the order a page load runs: [`index.html`](walkthrough/client/index.html.md) (no-flash script) →
       [`main.tsx`](walkthrough/client/src/main.tsx.md) → [`App.tsx`](walkthrough/client/src/App.tsx.md) →
       [`app/store.ts`](walkthrough/client/src/app/store.ts.md), [`app/hooks.ts`](walkthrough/client/src/app/hooks.ts.md) →
       [`features/auth/authSlice.ts`](walkthrough/client/src/features/auth/authSlice.ts.md), [`features/theme/themeSlice.ts`](walkthrough/client/src/features/theme/themeSlice.ts.md) →
       [`api/api.ts`](walkthrough/client/src/api/api.ts.md) → [`api/baseQuery.ts`](walkthrough/client/src/api/baseQuery.ts.md) (most important) →
       [`authApi`](walkthrough/client/src/api/authApi.ts.md), [`usersApi`](walkthrough/client/src/api/usersApi.ts.md),
       [`friendsApi`](walkthrough/client/src/api/friendsApi.ts.md), [`postsApi`](walkthrough/client/src/api/postsApi.ts.md) (optimistic likes),
       [`storiesApi`](walkthrough/client/src/api/storiesApi.ts.md), [`types`](walkthrough/client/src/api/types.ts.md) →
       [`routes.tsx`](walkthrough/client/src/routes.tsx.md) → [`components/guards.tsx`](walkthrough/client/src/components/guards.tsx.md),
       [`Layout`](walkthrough/client/src/components/Layout.tsx.md) →
       pages: [`auth`](walkthrough/client/src/pages/auth.tsx.md), [`FeedPage`](walkthrough/client/src/pages/FeedPage.tsx.md),
       [`PostPage`](walkthrough/client/src/pages/PostPage.tsx.md), [`ProfilePage`](walkthrough/client/src/pages/ProfilePage.tsx.md),
       [`FriendsPage`](walkthrough/client/src/pages/FriendsPage.tsx.md), [`SearchPage`](walkthrough/client/src/pages/SearchPage.tsx.md),
       [`SettingsPage`](walkthrough/client/src/pages/SettingsPage.tsx.md), [`NotFoundPage`](walkthrough/client/src/pages/NotFoundPage.tsx.md) →
       components: [`PostCard`](walkthrough/client/src/components/PostCard.tsx.md), [`Composer`](walkthrough/client/src/components/Composer.tsx.md),
       [`Comments`](walkthrough/client/src/components/Comments.tsx.md), [`Stories`](walkthrough/client/src/components/Stories.tsx.md),
       [`FriendButton`](walkthrough/client/src/components/FriendButton.tsx.md), [`UserRow`](walkthrough/client/src/components/UserRow.tsx.md),
       [`Avatar`](walkthrough/client/src/components/Avatar.tsx.md), [`ThemeToggle`](walkthrough/client/src/components/ThemeToggle.tsx.md),
       [`ui`](walkthrough/client/src/components/ui.tsx.md) →
       [`lib/errors.ts`](walkthrough/client/src/lib/errors.ts.md), [`lib/time.ts`](walkthrough/client/src/lib/time.ts.md) →
       "Updated in M4" sections of `index.css`, `package.json`, `.env.example` →
       tests: [`test/server.ts`](walkthrough/client/src/test/server.ts.md), [`test/setup.ts`](walkthrough/client/src/test/setup.ts.md),
       [`test/render.tsx`](walkthrough/client/src/test/render.tsx.md), [`api/baseQuery.test.ts`](walkthrough/client/src/api/baseQuery.test.ts.md),
       [`App.test.tsx`](walkthrough/client/src/App.test.tsx.md)
   13. **M5 chat and real-time**, following one message: [`schemas/chats.ts`](walkthrough/server/src/schemas/chats.ts.md) →
       [`realtime/events.ts`](walkthrough/server/src/realtime/events.ts.md) →
       [`realtime/socket.ts`](walkthrough/server/src/realtime/socket.ts.md) (most important) →
       [`services/chats.ts`](walkthrough/server/src/services/chats.ts.md) (most important) →
       [`realtime/hub.ts`](walkthrough/server/src/realtime/hub.ts.md), [`realtime/presence.ts`](walkthrough/server/src/realtime/presence.ts.md) →
       models ([`Chat`](walkthrough/server/src/models/Chat.ts.md), [`Message`](walkthrough/server/src/models/Message.ts.md),
       [`Notification`](walkthrough/server/src/models/Notification.ts.md), [`User` (M5 section)](walkthrough/server/src/models/User.ts.md)) →
       [`routes/chats.ts`](walkthrough/server/src/routes/chats.ts.md), [`routes/notifications.ts`](walkthrough/server/src/routes/notifications.ts.md),
       [`services/notifications.ts`](walkthrough/server/src/services/notifications.ts.md) →
       "Updated in M5" sections of `tokens.ts`, `friends.ts`, `posts.ts`, `auth.ts`, `cleanup.ts`, `app.ts`, `server.ts`, `server/package.json` →
       server tests: [`helpers/realtime.ts`](walkthrough/server/test/helpers/realtime.ts.md), [`helpers/chat.ts`](walkthrough/server/test/helpers/chat.ts.md),
       [`m5-tests.md`](walkthrough/server/test/m5-tests.md) →
       client: [`realtime/realtime.ts`](walkthrough/client/src/realtime/realtime.ts.md) (most important),
       [`realtime/cache.ts`](walkthrough/client/src/realtime/cache.ts.md), [`realtime/events.ts`](walkthrough/client/src/realtime/events.ts.md),
       [`RealtimeProvider`](walkthrough/client/src/realtime/RealtimeProvider.tsx.md),
       [`features/chat/chatSlice.ts`](walkthrough/client/src/features/chat/chatSlice.ts.md),
       [`api/chatsApi.ts`](walkthrough/client/src/api/chatsApi.ts.md) →
       [`ChatsPage`](walkthrough/client/src/pages/ChatsPage.tsx.md), [`ChatList`](walkthrough/client/src/components/chat/ChatList.tsx.md),
       [`Conversation`](walkthrough/client/src/components/chat/Conversation.tsx.md), [`NewGroupForm`](walkthrough/client/src/components/chat/NewGroupForm.tsx.md),
       [`NotificationsPage`](walkthrough/client/src/pages/NotificationsPage.tsx.md), [`lib/chat.ts`](walkthrough/client/src/lib/chat.ts.md) →
       "Updated in M5" sections of `Layout`, `ProfilePage`, `App`, `main`, `store`, `api`, `friendsApi`, `types`, `routes`, `vite.config`, `.env.example`, `package.json` →
       client tests: [`test/fakeSocket.ts`](walkthrough/client/src/test/fakeSocket.ts.md),
       [`cache.test.ts`](walkthrough/client/src/realtime/cache.test.ts.md), [`chat.test.tsx`](walkthrough/client/src/components/chat/chat.test.tsx.md)
   14. **M6 calls**, following one call: [`models/Call.ts`](walkthrough/server/src/models/Call.ts.md) →
       [`schemas/calls.ts`](walkthrough/server/src/schemas/calls.ts.md) →
       [`services/calls.ts`](walkthrough/server/src/services/calls.ts.md) (most important) →
       [`services/iceServers.ts`](walkthrough/server/src/services/iceServers.ts.md), [`routes/calls.ts`](walkthrough/server/src/routes/calls.ts.md) →
       "Updated in M6" sections of `realtime/socket.ts`, `realtime/hub.ts`, `realtime/events.ts`, `config/env.ts`, `.env.example`,
       `app.ts`, `server.ts`, `cleanup.ts`, `Notification.ts`, `docker-compose.yml` →
       server tests: [`m6-tests.md`](walkthrough/server/test/m6-tests.md) →
       client: [`calls/callManager.ts`](walkthrough/client/src/calls/callManager.ts.md) (most important),
       [`features/call/callSlice.ts`](walkthrough/client/src/features/call/callSlice.ts.md), [`calls/context.ts`](walkthrough/client/src/calls/context.ts.md),
       [`api/callsApi.ts`](walkthrough/client/src/api/callsApi.ts.md) →
       [`CallOverlay`](walkthrough/client/src/components/call/CallOverlay.tsx.md), [`CallButtons`](walkthrough/client/src/components/call/CallButtons.tsx.md),
       [`CallsPage`](walkthrough/client/src/pages/CallsPage.tsx.md), [`lib/duration.ts`](walkthrough/client/src/lib/duration.ts.md) →
       "Updated in M6" sections of `realtime/realtime.ts` (token refresh), `events`, `types`, `api`, `store`, `App`, `main`, `Layout`,
       `ChatList`, `Conversation`, `NotificationsPage`, `routes`, `test/render.tsx` →
       client tests: [`test/fakeWebRTC.ts`](walkthrough/client/src/test/fakeWebRTC.ts.md),
       [`callManager.test.ts`](walkthrough/client/src/calls/callManager.test.ts.md), [`call.test.tsx`](walkthrough/client/src/components/call/call.test.tsx.md),
       [`tokenRefresh.test.ts`](walkthrough/client/src/realtime/tokenRefresh.test.ts.md) →
       real browsers: [`playwright.config.ts`](walkthrough/playwright.config.ts.md), [`e2e/`](walkthrough/e2e/calls.spec.ts.md),
       [`bench/call-setup.bench.ts`](walkthrough/bench/call-setup.bench.ts.md)
   15. **M7 several instances**: [`db/redis.ts`](walkthrough/server/src/db/redis.ts.md) →
       "Updated in M7" sections of `realtime/presence.ts` (most important), `realtime/socket.ts`, `middleware/rateLimits.ts`,
       `routes/health.ts`, `app.ts`, `server.ts`, `config/env.ts`, `.env.example`, `events` (both), `services/chats.ts` (9 → 6 round trips) →
       server tests: [`m7-tests.md`](walkthrough/server/test/m7-tests.md), "Updated in M7" of `test/helpers/realtime.ts`, `test/helpers/app.ts` →
       client: "Updated in M7" of `realtime/realtime.ts`, `test/fakeSocket.ts`, `chat.test.tsx` →
       containers: [`.dockerignore`](walkthrough/dockerignore.md), [`server/Dockerfile`](walkthrough/server/Dockerfile.md),
       [`deploy/web.Dockerfile`](walkthrough/deploy/web.Dockerfile.md), [`deploy/nginx.conf`](walkthrough/deploy/nginx.conf.md),
       [`deploy/docker-compose.scale.yml`](walkthrough/deploy/docker-compose.scale.yml.md) →
       measuring: [`bench/socket-load.mts`](walkthrough/bench/socket-load.mts.md), [`bench/endpoint-count.mts`](walkthrough/bench/endpoint-count.mts.md)
   16. Tooling: [`package.json`](walkthrough/package.json.md), [`docker-compose.yml`](walkthrough/docker-compose.yml.md), [`ci.yml`](walkthrough/.github/workflows/ci.yml.md), [`eslint.config.js`](walkthrough/eslint.config.js.md), [small config files](walkthrough/gitignore-and-editor-config.md)
5. [`GLOSSARY.md`](GLOSSARY.md): look up any term.
6. [`INTERVIEW_PREP.md`](INTERVIEW_PREP.md): grows each milestone; finished in M9.

## Folder map

| Path | Contents |
|---|---|
| `walkthrough/<path>.md` | one file per source file in the code repo, same path |
| `milestones/MX-summary.md` | per-milestone summary, 10 interview Q&As, 5 teach-back questions |
| `GLOSSARY.md` | every term, analogy first |
| `INTERVIEW_PREP.md` | story, pitches, demo script, top questions, resume bullets |
