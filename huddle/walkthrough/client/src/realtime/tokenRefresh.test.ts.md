# `client/src/realtime/tokenRefresh.test.ts`

2 tests: `tokenExpiry` reads `exp` from a token (and returns `null` for junk), and when the store
gets a new access token while the socket is connected, the realtime module emits
`auth:refresh { token }` with it. The server side of the same feature is tested in
`server/test/calls.test.ts`.
