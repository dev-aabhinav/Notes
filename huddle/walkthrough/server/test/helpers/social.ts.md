# `server/test/helpers/social.ts`: shared test helpers

`auth(session)` builds the Bearer header; `befriend(t, a, b)` sends and accepts a request through
the real API; `postText(t, s, text)` creates a post and returns its id. They were copied in two M2
test files; with posts and stories needing them too, they moved here (three uses → extract).
