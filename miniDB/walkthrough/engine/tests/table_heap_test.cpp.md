# Walkthrough: `engine/tests/table_heap_test.cpp` (M5)

| Test | What it proves |
|---|---|
| `SlottedPageTest.InsertUntilFullThenRowsReadBack` | 39 rows of 92 bytes fit: (4096 - 24) / (92 + 8 + 4) |
| `...FreedSpaceIsReusedThroughCompactionWithStableSlots` | a 1,200-byte row fits only after compaction; other rows keep their slots |
| `...TombstonesUnmarkAndReclaim` | tombstone / unmark / reclaim only for finished deleters |
| `...CompactionDropsOnlyTrailingFreeSlots` | slot 1 stays (slot 2 is after it), 3 and 4 go |
| `...RandomOperationsMatchAModel` | 5,000 random ops vs a `std::map`, free-space arithmetic each step |
| `TableHeapTest.InsertGetDeleteAcrossManyPages` | 1,000 rows over 10+ pages, 16-frame pool (evictions) |
| `...AbortUndoesByRidAroundOtherTransactionsChanges` | rollback by RID keeps another committed transaction's rows on the same pages |
| `...TombstonesAreReclaimedOnlyAfterTheDeleterFinishes` | running deleter: new pages; committed deleter: space reused |
| `...CrashRecoveryKeepsCommittedAndRollsBackTheLoser` | fork + kill -9: committed rows exact, loser's inserts and deletes undone |
| `...CrashInsideAPageAppendIsUndonePhysically` | kill between the two page writes of a page append: the chain ends where it did |

Mutations caught: undo of delete does nothing; undo of insert does nothing; reclaim while the deleter runs.
