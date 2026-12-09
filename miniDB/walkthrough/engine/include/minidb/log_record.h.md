# Walkthrough: `engine/include/minidb/log_record.h` (M2)

## What it is for
The vocabulary of the write-ahead log: which kinds of records exist, what each one carries, and the exact
byte layout on disk. Implementation in `src/log_record.cpp.md`. Design reasoning in ADR 0017.

**Analogy.** The register's line formats. "Page 7, bytes 24-40 changed from X to Y." "Transaction 3
committed." "Finished inserting key 42 into the catalog." "Undid that insert; continue undoing from line
1,100."

## The record types

| Type | Written by | Payload | Redo | Undo |
|---|---|---|---|---|
| `kBegin` | `TransactionManager::Begin` | - | - | end of this transaction's chain |
| `kCommit` | `Commit` (then fsync) | - | - | (winners are never undone) |
| `kAbort` | end of a rollback | - | - | (finished) |
| `kPageWrite` | `PageGuard` on release | page, offset, before, after | write `after` if `page_lsn < lsn` | write `before` (only if the operation never finished) |
| `kClrPage` | physical undo | page, offset, after, undo_next | write `after` | never; jump to `undo_next` |
| `kOpEnd` | end of a tree Insert/Remove | op, tree, key, value, undo_next | - | run the inverse operation, then log `kClr` |
| `kClr` | after a logical undo | undo_next | - | never; jump to `undo_next` |
| `kCheckpoint` | `Database::Checkpoint` | running txns, next txn id | - | - |

```mermaid
flowchart RL
    subgraph "transaction 5's chain (prev_lsn links, newest on the right)"
      B[BEGIN] --- W1[PAGE_WRITE leaf] --- E1["OP_END insert k1, undo_next=BEGIN"] --- W2[PAGE_WRITE leaf] --- W3[PAGE_WRITE new leaf] --- W4[PAGE_WRITE parent] --- E2["OP_END insert k2, undo_next=E1"]
    end
```
Undoing transaction 5 from the end: `E2` is undone logically (remove k2) and its `undo_next` jumps
straight to `E1`, skipping W2..W4 (the split's page details); then `E1` (remove k1) jumps to BEGIN.

## Line by line

```cpp
enum class LogRecordType : std::uint16_t { kInvalid = 0, kBegin = 1, ... kCheckpoint = 8 };
```
Fixed 2-byte size because it is written to disk. `kInvalid = 0`: zero bytes never decode as a real type.

```cpp
enum class OpKind : std::uint8_t { kInsert = 1, kRemove = 2 };
```
Which logical operation an `OP_END` describes. M5 adds table-heap operations here.

```cpp
struct LogRecord {
    LogRecordType type; lsn_t lsn; lsn_t prev_lsn; txn_id_t txn_id; std::uint32_t size;
    page_id_t page_id; std::uint16_t offset; std::vector<char> before; std::vector<char> after;
    lsn_t undo_next;
    OpKind op; page_id_t tree_header_page; std::int64_t key; std::int64_t value;
    std::vector<std::pair<txn_id_t, lsn_t>> active_txns; txn_id_t next_txn_id;
    std::string Describe() const;
};
```
One "fat" struct for all types: only the fields of the record's type are meaningful. Simpler than a class
hierarchy or `std::variant` for 8 small types, at the cost of a few unused fields in memory (records are
short-lived; they are not stored in bulk).
- `prev_lsn`: the same transaction's previous record. This **backward chain** lets rollback visit only
  one transaction's records, newest first, without scanning the log.
- `undo_next`: in compensation records and `OP_END`, "the next record to undo is this one", which is how
  finished work is skipped.
- `offset` is 16 bits: a page is 4096 bytes, so offsets fit.
- `Describe()` produces the human-readable lines the dashboard's recovery log will show.

```cpp
constexpr std::size_t kLogRecordHeaderSize = 40;
constexpr std::size_t kMaxLogRecordSize = kLogRecordHeaderSize + 8 + 2 * kPageSize;
```
Layout comment in the header spells out every field's offset (size, crc, lsn, prev_lsn, txn_id, type,
6 reserved bytes = 40). The maximum size (a whole-page before + after image) bounds how much the log
buffer must be able to hold and how big a "size" field can be before it is treated as corruption.

```cpp
void SerializeLogRecord(LogRecord& record, std::vector<char>* out);
std::optional<LogRecord> DeserializeLogRecord(const char* data, std::size_t available);
```
`Serialize` appends to an existing byte vector (the log buffer) and fills in `record.size`.
`Deserialize` returns `std::nullopt` for anything that is not a complete, valid record. **That return
value is how recovery finds the end of the log.**

## Interview angle
"What is a CLR and why is it never undone?" A compensation log record describes an undo step. If a crash
happens during rollback, recovery redoes the CLRs (so the undo work is not lost) and continues undoing
from their `undo_next`, so nothing is undone twice and rollback always makes progress.

## M5
- `tree_header_page` -> `op_page`; `key` is now `std::string` (any key size).
- `OpKind` gained `kHeapInsert = 3` and `kHeapDelete = 4` (table heap; `op_page` = the row's page,
  `value` = its slot, no key).
