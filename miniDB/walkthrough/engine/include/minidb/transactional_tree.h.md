# Walkthrough: `engine/include/minidb/transactional_tree.h` (M4)

## What it is for
The B+ tree as transactions see it: every call takes the locks its isolation level requires, then runs the
plain B+ tree operation. `BPlusTree` itself knows nothing about locks (only page latches): one class for
"how to store keys", one for "who may see which keys when".

## The protocol (also in the code comment)
| operation | READ UNCOMMITTED | READ COMMITTED | SERIALIZABLE |
|---|---|---|---|
| Get | no locks | IS tree, S key, released right after | IS tree, S key, held |
| Scan | no locks | S tree, released right after | S tree, held |
| Insert / Remove / Put | IX tree, X key, held | same | same |

- **Writes are strict at every level.** Otherwise a rollback's logical undo could remove a key another
  transaction had re-inserted meanwhile.
- **Locks before latches:** all locks for a call are taken before the tree is touched. A lock wait can last as
  long as another transaction; waiting for it while holding a page latch would stall everyone else who needs
  that page, and could deadlock with the lock holder (who may need that page to finish).
- Any call can throw `TransactionAbortedError`.

## API
`Get`, `Insert` (false if the key exists), `Remove` (false if absent), `Put` (Remove + Insert under one X
lock: undone as two logged operations), `Scan(lo, hi)` (half-open `[lo, hi)`).
