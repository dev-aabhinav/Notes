# Walkthrough: `engine/tests/wal_test.cpp` (M2)

Unit tests for the log's building blocks, no crashes involved. Fixture `WalTest` names files
`wal_test_<pid>_<test>.wal/.db` and removes them.

| Test | What it proves |
|---|---|
| `Crc32Test.StandardCheckValue` | `Crc32("123456789") == 0xCBF43926`: it is the standard CRC-32 |
| `LogRecordTest.EveryTypeRoundTrips` | every payload shape survives serialize -> deserialize with all fields equal |
| `LogRecordTest.DamagedRecordsAreRejected` | truncation at 0/10/40/size-1 bytes, a flipped bit in header/payload/last byte, and 200 zero bytes are all rejected |
| `AppendAssignsGrowingLsnsAndChainsTransactions` | first LSN is 16 (after the file header), LSNs grow by record size, `prev_lsn` chains the transaction |
| `ReadsFromBufferAndFromFile` | a record can be read back before and after flushing; non-boundary offsets are rejected |
| `FlushUntilSyncsOnlyWhenNeeded` | the first `FlushUntil` fsyncs once; a second one for the same LSN does not |
| `ReopenedLogKeepsRecords` | destructor flushes; a reopened log reads old records |
| `TruncateCutsTheTailAndAppendingContinues` | after `TruncateTo`, the next append lands exactly at the cut |
| `BeginWriteLogsExactlyTheChangedBytes` | two writes at offsets 100 and 200 produce ONE record covering [100, 205), before-image zeros, page LSN stamped |
| `UnchangedPageProducesNoRecord` | BeginWrite without changes logs nothing |
| `UnloggedWritesAreRefusedUnderWal` | `MarkDirty` without BeginWrite, and `BeginWrite(nullptr)`, both throw |
| `EvictingADirtyPageForcesTheLogFirst` | the WAL rule: evicting a dirty page from a 1-frame pool makes its record durable first and counts one forced flush |

`EXPECT_EQ(r->after.size(), 105u)`: the range is from the first changed byte (100) to the last (204),
inclusive: 105 bytes, including the 95 unchanged bytes in between. That one assertion documents why the
log volume is high (ADR 0017).

## M4: `ObserverHearsOfDurableBytesBeforeOtherThreads`

A regression test for the bug behind the rare 4-thread power-loss failure (see `log_manager.cpp.md`, Sync).
It makes the race deterministic instead of waiting for a lucky kill:

1. The observer sets `in_observer` and then **spins until `release`**, so thread `flusher` is held inside
   `Sync`, after the fsync.
2. A second thread calls `FlushUntil` for the same LSN.
3. After 100 ms the test checks whether that call already returned. It must not: the bytes are durable,
   but the observer has not finished, so nobody else may treat them as durable yet.
4. `release` lets both threads finish; both are joined, so nothing outlives the test.

With the old order (store, then observer) the second call returned through the lock-free fast path and
the test failed; with the fix it waits for the mutex. The 100 ms is only how long the test is willing to
watch for a wrong early return; it cannot make the correct code fail.

C++ used: `std::atomic<bool>` flags shared between threads, `std::this_thread::yield()` in a spin-wait,
lambdas capturing by reference (`[&]`), `std::thread::join`.


## M5
- Round-trip test covers an OP_END with a 43-byte key (including NUL bytes) and checks `op` and `op_page`.
- `ObserverHearsOfDurableBytesBeforeOtherThreads` gained an `armed` flag: setting an observer now calls
  it once immediately, and that first call must not block.
