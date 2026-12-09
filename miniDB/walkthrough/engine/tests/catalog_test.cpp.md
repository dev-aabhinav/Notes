# Walkthrough: `engine/tests/catalog_test.cpp` (M5)

| Test | What it proves |
|---|---|
| `NewDatabaseHasAnEmptyCatalogOnPageZero` | bootstrap |
| `TablesIndexesAndRowsSurviveReopen` | catalog loaded from system tables; IndexScan in (city, age) order |
| `InvalidDdlIsRejected` | duplicate / uppercase / `mdb_` names, rows wider than a page, unknown table or column |
| `UniqueIndexOverDuplicatesFailsCleanly` | the failed DDL leaves nothing, even after reopen |
| `IndexesStayInStepWithTheHeap` | 60 rounds of random inserts/deletes (some aborted), 3 indexes: `CheckTableConsistency` after each; IndexScan = filtered scan; Delete returns the deleted row |
| `UniqueIndexRejectsDuplicatesButAllowsManyNulls` | exact error message; NULLs allowed twice; failed insert leaves nothing |
| `UniqueConflictWaitsForTheRunningHolder` | second inserter waits; succeeds if the holder aborts, `DuplicateKeyError` if it commits |
| `DirtyReadOnlyUnderReadUncommitted` | RU sees an uncommitted row; RC waits, then sees none |
| `SerializableIndexScanHasNoPhantoms` | the writer is blocked until the reader commits; both reads equal |
| `CreateIndexWhileWritersRun` | builds while 3 threads insert; afterwards heap and both indexes agree |
| `ContendedUniqueInsertsAndDeletes` | 4 threads, 16 ids, UNIQUE: rows = inserts - deletes, indexes consistent. **Found the unique-key rollback bug.** |
| `CrashRecoveryKeepsHeapAndIndexesInStep` | kill -9 with a loser that inserted and deleted: rows exact, indexes consistent |

Timing: assertions like "still waiting after 100 ms" can only fail if the code is wrong (a correct
implementation is blocked however long we wait); assertions that need something to HAVE happened
wait for it explicitly (`commits >= 3`), never for a fixed time. (The M4 lesson.)
