# Walkthrough: `server/tests/server_test.cpp` (M7)

**How the tests run the server.** The fixture (line 37) builds the real objects in the test process: a fresh
database seeded small (300 users, 1,000 orders), a `VisitorManager` without the background sweeper, a
`CrashLab` pointing at the real worker binary (path baked in by CMake), and an `ApiServer` bound to port 0 (any
free port) and served on a thread. Requests go through cpp-httplib's *client* over real TCP. So every test
exercises routing, headers, JSON and the engine together, not mocks.

| Test (line) | What it proves |
|---|---|
| `JsonWriterTest.ProducesValidEscapedJson` (101) | escaping, control characters, invalid UTF-8 replaced, valid UTF-8 kept, 2^53 + 1 as a string, commas |
| `SeedTest.AnInterruptedSeedIsRedone` (119) | a partial seed (crash during the first start) is dropped and redone; a complete one is left alone |
| `HealthSessionsAndQueries` (139) | health + CORS header; a 32-hex token; a query result; a syntax error with line 1, column 26; 401 bad token; 400 empty body; 404 unknown path |
| `VisitorsAreIsolatedOverHttp` (164) | A's table is invisible to B; shared tables read-only; `/api/tables` per visitor with no `v_` names; a transaction spans two HTTP requests |
| `LimitsBodySizeAndRate` (184) | a 20 KB body gets 413; a burst beyond the bucket gets some 429s |
| `ForwardedForCannotBeSpoofed` (198) | behind a proxy, varying fake first `X-Forwarded-For` entries still count against the real (last) address: 10 of 15 succeed |
| `QueryEventsCarryAShortStatementKind` (223) | `select ...` gives `SELECT`; a 5,000-character word gives 16 `X`s |
| `IntrospectionEndpoints` (238) | tree nodes with decoded keys and truncation at `max_nodes`; 404s; visitor indexes only with the token; buffer pool frames; WAL records; metrics; 400 for malformed numbers |
| `EventStreamDeliversBatchesAndReleasesItsSlot` (270) | a viewer receives `tick` messages with commit *events*; a stale `since` from a previous run still receives events; both stream slots are given back |
| `IdleVisitorsAreSweptAndTheirTablesDropped` (313) | expiry drops tables and rolls back the open transaction; 10 sessions per address then refusal; 50 visitors get 50 distinct prefixes |
| `RateLimiterForgetsOldAddresses` (346) | the per-address limiter empties after its window |
| `CrashLabKillsRecoversAndVerifies` (364) | a real fork/exec/SIGKILL/recover run: `done`, verified, total 20,000, killed by SIGKILL, recovery log lines, transfers committed before the kill; 409 while running and during the cooldown; the second run on a fresh database |

## Lessons recorded in these tests
- **Match what you mean.** The stream test first looked for `"commit"` in the received text, but every tick
  contains the *counter* `"commit":N`, so the test passed even with events broken. It now looks for
  `"commit",` (the event array form) and was checked by re-introducing the bug: it failed.
- **A test that waits must be able to give up.** The same test hung forever when events stopped (its viewer
  only disconnected on success). The viewer now gives up after 20 queries.
- Each bug fixed while writing the M7 notes has a test that was checked against the old code (mutation
  check): the stream cursor, the X-Forwarded-For address, the limiter cleanup, the fresh lab database.

## C++ features used here
- A lambda that returns `false` to stop a streaming download (`c.Get(path, [&](const char*, size_t) {...})`).
- `std::atomic<bool>` flags shared between the test thread and the viewer thread.

## M8 changes
| Test | What it proves |
|---|---|
| `TreeSearchPath` | path starts at the root (compared with `/api/tree`'s first node), `found` true/false, composite-key prefixes (`pune` and `pune, 30`), 400 for a non-integer, too many values or an empty key, 404 for an unknown index |
| `LoadTestRunsMeasuresAndCoolsDown` | 400 bad workload, 401 without a token, 202 then 409 while running; a mixed run finishes with no errors, writes > 0 and at most `max_inserts`, 4 windows of 250 ms in a 1 s run, p99 ≥ p50; the private table is invisible to visitors; 409 during the cooldown, then a read run with no writes |

The fixture now builds a `LoadTest` with a 1 s duration and 1 s cooldown.
| `BodylessPostsAnswerAtOnce` | a raw TCP `POST` without `Content-Length` to each body-less endpoint is answered within 2 s (201 or 401). httplib's own client always sends `Content-Length`, so the test writes the request by hand. Checked against the old handler: it fails ("no answer within 3 s"). |

## M9 changes
`CheckpointerTest.CheckpointsTruncateTheLogWhileTheServerRuns`: see `checkpointer.cpp.md`.
