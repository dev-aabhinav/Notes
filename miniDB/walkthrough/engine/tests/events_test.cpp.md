# Walkthrough: `engine/tests/events_test.cpp` (M7)

| Test | What it proves |
|---|---|
| `ReadersSeeEventsInOrderAndKnowWhatTheyMissed` (line 17) | Numbering starts at 1; `Since(7)` returns 8..10; `max` caps the batch; after 4,096 + 50 more events a reader at 5 gets exactly the newest 4,096 and `missed = last - 4096 - 5`; counts survive the ring wrapping. |
| `ConcurrentPublishersNeverLoseOrDuplicateSequenceNumbers` (line 40) | 4 threads x 500 publishes give exactly 1..2000 with no gaps. Also run under TSan. |
| `PoolSnapshotsWhileWritersRun` | One thread takes buffer pool snapshots in a loop while inserts write pages. Under TSan this reported a data race in `Snapshot` (reading page bytes without the page latch); it passes since `Snapshot` try-latches each page. |
| `DatabaseFilesTest.AreClosedOnExec` | Every descriptor of an open database that points at its files has `FD_CLOEXEC` (checked through `/proc/self/fd` and `fcntl`). Fails if any engine `open` drops `O_CLOEXEC` (checked). |
| `EngineActivityIsPublished` (line 57) | A real database with a 16-frame pool: inserting 2,000 wide rows produces splits, a new root, commits, evictions and log flushes; a checkpoint publishes exactly one event; deleting every row produces merges; the WAL's recent LSNs and the pool snapshot are available. |

**Why a 16-frame pool:** about 60 heap pages must pass through 16 frames, so evictions are guaranteed.
**Why 90-character rows:** fewer rows per page means more pages, more splits and more evictions with
fewer rows, which keeps the test fast.

`crashtest::RemoveDatabaseFiles` is reused from the crash tests (`crash_workload.h`) to start and end clean.
