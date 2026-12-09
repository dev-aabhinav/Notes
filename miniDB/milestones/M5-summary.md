# M5 summary: tables, catalog and secondary indexes

## What was built and why
Until M5 the engine stored only `int64 -> int64` pairs. Now it stores **tables**:

- **Byte keys in the B+ tree** (ADR 0025): each tree has one key size (1-256 bytes), keys compared
  with memcmp. Column values are encoded so that memcmp order = SQL order (null flag, big-endian
  integers with the sign bit flipped, zero-padded strings), plus the RID as a suffix (duplicates) or
  zeros (UNIQUE: the tree's duplicate refusal becomes the uniqueness check).
- **Schemas and rows**: INTEGER, VARCHAR(n), NULL; rows as null bitmap + fixed part + strings.
- **Slotted pages and the table heap** (ADR 0026): RIDs stay valid while rows move inside a page;
  deletes leave tombstones until the deleter finishes; insert/delete are logged operations undone
  logically by RID.
- **Catalog** (ADR 0027): page 0 + three system tables; DDL in its own transaction; CREATE INDEX
  builds under an exclusive table lock and publishes before committing.
- **TableManager** (ADR 0028): keeps the heap and every index in step; table S locks for reads,
  IX + row X for writes, X on unique key values.

```mermaid
flowchart TD
    TM["TableManager: locks, heap + every index in step"] --> H["TableHeap: slotted pages, tombstones"]
    TM --> I["B+ trees with byte keys (key_codec)"]
    TM --> LM["LockManager: table / row / unique-key locks"]
    C["Catalog: page 0 + mdb_tables / mdb_columns / mdb_indexes"] --> H
    C --> I
    H --> WAL["WAL: PAGE_WRITE + OP_END(heap insert/delete)"]
    I --> WAL
```

## Verified results (all in `bench/results/`, shared 4-vCPU VM)
| Check | Result |
|---|---|
| Tests (Release, ASan+UBSan, TSan; locally and in CI) | 201 / 201 |
| All eight crash tests x 240 runs, 6 processes in parallel, after the fixes | 1,920 / 1,920 |
| 4-thread crash runs after the fixes (kill only / + power loss) | 1,000 / 1,000 and 1,000 / 1,000 |
| Tables with a UNIQUE and a composite index, 4 threads, kills (row count, sum, index consistency exact) | 300 / 300, and 300 / 300 with power loss |
| Inserts/sec with 0 / 1 / 2 indexes (fsync off) | 72k / 27k / 16k |
| Point lookup: unique index vs full scan of 100,000 rows | 3.7 us vs 24.9 ms |
| Range query index/scan time at 1% / 10% / 30% / 100% of rows | 0.05x / 0.38x / 1.05x / 3.4x |
| B+ tree single-thread cost of byte keys (read / mixed / write-heavy) | -10% / -7% / -27% |
| Mutations caught (heap undo, reclaim, table locks, unique conflicts, key encoding, ...) | 10 / 10 (plus one control correctly not caught) |

## Bugs found and fixed (the main lesson of M5)
| Bug | How it was found | Fix |
|---|---|---|
| **Log at open trusted without fsync**: a killed process's unsynced log bytes were treated as durable; recovery wrote pages built on them; a later power loss could remove the records | parallel stress of the 4-thread power-loss test (tree invalid / partial transaction) -> reasoning -> a deterministic test that failed ("leaf chain broken") | fsync the log in the LogManager constructor |
| **Undo order across losers** (since M3): one loser's unfinished operation was undone physically AFTER another loser's later operations were undone logically; those inverse operations had borrowed from that page, and the before-image overwrote them | diagnostics I added (which count the contents match, first differing key) + the crashed files saved aside, replayed deterministically, then a WAL dump showing the order; a deterministic test needed three attempts to build the exact tree shape | phase 1 undoes every loser's unfinished operation, phase 2 everything else |
| **Unique key rollback anomaly**: T1 deletes id 5, T2 inserts id 5, T1 aborts -> two rows with id 5 | new contended test: "index by_id has 11 entries for 12 rows" | X lock on each unique key value (hash of its bytes) |
| **ABA on RIDs** under READ COMMITTED (slot reused between finding and deleting a row) | design review while writing the table crash test | `Delete` returns the row it deleted; callers check |
| Test model: a second simulated power cut could remove bytes the first kept | a "matches done - 1" failure after the two fixes | after a cut, the surviving file is durable |
| Slotted page: compaction could drop the free slot Insert had just picked | while writing it | choose the slot again after compacting |
| My own mistake: mutation helper left a mutated binary (two false failures) | the next full run | helper now rebuilds after restoring |
| Scan iterator re-descended by recursion (one stack level per failed try-latch, unbounded) | a TSan lock-order report whose stack showed 20+ nested `SkipToValid` / `Begin` frames | re-descend inside the loop (`FindLeaf`); suppression names the iterator (the try-latch was inlined) |

The M4 binary passed 360 stress runs where the pre-fix M5 binary failed 3: the undo-order bug existed
since M3 but M5's timing exposed it. The M3 result files ("1,000 / 1,000 passed") were true for those
runs; the README now says they did not hit these bugs and links the re-run.

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Fixed-size memcmp keys | Schema-agnostic tree and simple nodes; VARCHAR keys padded to full length (209 bytes for VARCHAR(200)). |
| Tombstones until the deleter finishes | Rollback always works by RID; space reused later (and only in the last page). |
| Catalog in system tables | Crash-safe for free; DDL commits on its own; CREATE INDEX blocks writers of that table. |
| Table-level S for reads | No phantoms, simple; readers wait for all writers of the table. |
| Unique key locks by hash | Fixed-size lock names; a collision only causes a needless wait. |

## How to run it
```bash
ctest --test-dir build                                                  # 201 tests
./build/unit_tests --gtest_filter='Catalog*:TableHeap*:SlottedPage*'    # tables and indexes
MINIDB_TABLE_KILLS=300 ./build/unit_tests --gtest_filter='*TablesWithIndexes*'
./build/bench_table 100000 3
```

## 10 interview questions (with model answers)

**1. How do you index a VARCHAR and an INTEGER together in a B+ tree that only compares bytes?**
Encode each column so memcmp order equals value order: a null flag byte (NULL first), integers as 8
big-endian bytes with the sign bit flipped, strings padded with zeros to their maximum length (so the
next column starts at a fixed offset), then the row id. Comparing the concatenation compares column 1,
then column 2 on ties - lexicographic order. I checked the property on random rows against a direct comparison.

**2. Why flip the sign bit?** Two's complement puts negative numbers' top bit at 1, so they would sort
after positives. Flipping it maps INT64_MIN..INT64_MAX onto 00..00..FF..FF in order.

**3. How do you support duplicate values and UNIQUE in the same tree?** Every key ends with an 8-byte
suffix: the RID for a normal index (duplicates become distinct keys), zeros for a UNIQUE one (equal
values give identical keys, which the tree refuses). NULLs get the RID even in UNIQUE, since NULL is
not equal to NULL.

**4. Why slotted pages?** Rows have different lengths and indexes point to them. A slot number is a
level of indirection: rows can move inside the page (compaction) while (page, slot) stays the same.

**5. Why not free a deleted row's space immediately?** If the deleting transaction rolls back, the row
must come back at the same RID, because index entries name it. The tombstone keeps slot and bytes until
the deleter has finished; only then can the space be reused.

**6. Why is heap undo logical (by RID) rather than restoring bytes?** Other transactions may have added
rows to the same page or compacted it since. Restoring old bytes would erase their rows; "free slot 3"
is right whatever the page looks like now.

**7. Tell me about a bug you found in your recovery code.** Two transactions were rolled back at a crash:
B was in the middle of an insert into a leaf, A had finished inserts to its right. Recovery undid A first
(newer records), logically; those removes made a leaf underflow and borrow a key from B's leaf. Then B's
undo restored the old bytes of its leaf, putting the borrowed key back: a duplicate across leaves. Physical
undo is only safe while nobody else has touched the page - and recovery's own logical undos are "somebody".
Fix: undo all unfinished operations first. A stress test found it about once in a hundred runs; diagnostics
and saved crash files made it reproducible; then I built a deterministic test.

**8. And the fsync bug?** After kill -9, the next process found log bytes in the file that had never been
fsynced and treated them as durable; recovery wrote data pages based on them; a power loss afterwards
could remove the records but keep the pages. Opening the log now fsyncs it first - PostgreSQL fsyncs its
data directory after a crash for the same reason.

**9. How do you keep a UNIQUE constraint correct with rollbacks?** Lock the key VALUE, not just rows. Without
it: T1 deletes id 5 (its entry goes), T2 inserts id 5, T1 aborts and its row comes back - two id 5s. With
an X lock on "id 5" held to commit, T2 waits for T1.

**10. When is an index scan slower than a full scan?** When it returns a large fraction of the table: one
random heap fetch per row versus one sequential pass. My measurement: 0.05x the scan time at 1% of rows,
break-even around 30%, 3.4x slower at 100%. The SQL planner needs selectivity estimates to choose.

## 5 teach-back questions for you
1. Encode the row (city='pune', age=-3) for an index on (city VARCHAR(8), age) with RID (12, 4), byte by byte, and show why it sorts before ('pune', 2).
2. Walk through a delete of row (7, 3) by T1 and T1's rollback: which log records, which page bytes, and why the slot cannot be reused in between.
3. Draw the two-loser recovery bug (B mid-insert, A finished inserts) and explain why "newest record first" is not enough.
4. Why does CREATE INDEX publish the new index before committing, and what would go wrong if it published after?
5. A READ COMMITTED transaction finds a row through an index and then deletes it by RID. What can go wrong in between, and how does the code detect it?
