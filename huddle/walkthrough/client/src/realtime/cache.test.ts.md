# `client/src/realtime/cache.test.ts`: tests for the merge helpers

7 tests on plain objects (no React, no Redux): new message at the front; same message ignored by
id or by `clientMessageId`; seq order kept when messages arrive out of order; an old message not
appended while older pages are unloaded; `maxSeq`; a message moves its chat to the top and
updates counter and preview; receipts only move forward and unread = `lastSeq − lastReadSeq`.

Pure functions are the cheapest code to test thoroughly: each case is a few lines and runs in
microseconds. Mutation check: removing the dedupe made 6 tests (here and in `chat.test.tsx`) fail.
