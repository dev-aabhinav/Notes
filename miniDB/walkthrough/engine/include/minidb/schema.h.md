# Walkthrough: `engine/include/minidb/schema.h` (M5)

**Library analogy.** The form every book's index card must follow: "title (text, at most 200
letters), year (a number), may be blank / must be filled". `Schema` is the form, `Row` one filled
card, `EncodeRow` how the card is written compactly into a box.

## Types
- `TypeId`: `kInteger` (int64) and `kVarchar` (string of at most n bytes, `1 <= n <= 200`).
- `Column`: name (lowercase identifier), type, length (n for VARCHAR), nullable. Static factories
  `Column::Integer("age")`, `Column::Varchar("name", 32, false)` read like the SQL they stand for.
- `Value`: `is_null`, `type`, `integer`, `text`. A plain struct rather than `std::variant` (three
  cases; fields read naturally). `operator==` treats NULL == NULL as true (for tests and row
  comparison); SQL comparison semantics are `CompareValues`' job.
- `CompareValues(a, b)`: NULL first, then integers numerically or strings byte by byte as unsigned
  (like memcmp). Throws if the types differ: comparing a number with a string is a caller bug.
- `Row = std::vector<Value>`.

## Schema
- Constructor validates: 1..32 columns, valid unique names, VARCHAR length in range.
- `IndexOf(name)`, `ToString()` ("id INTEGER NOT NULL, name VARCHAR(32)") and `Parse` (its inverse).
- `Validate(row)` returns "" or a sentence for the user: count, NOT NULL, type, length, NUL byte.
- `MaxRowSize()`: the largest encoding; the catalog refuses tables whose rows could exceed a page.

## Row format

```mermaid
flowchart LR
    A["null bitmap<br/>ceil(n/8) bytes"] --> B["fixed part<br/>INTEGER: 8 bytes<br/>VARCHAR: offset u16 + length u16"] --> C["strings<br/>in column order"]
```
Example: `(1, 'ann', NULL, 'pune')` with `id INTEGER, name VARCHAR(16), age INTEGER, city VARCHAR(8)`:
bitmap `0b0100` (column 2 is NULL), then 8 bytes for 1, (25, 3) for name, 8 zero bytes for age,
(28, 4) for city, then `annpune`. Total 25 + 7 = 32 bytes.

Why a fixed part: column i's bytes are at a position computed from the schema alone, so reading one
column never parses the ones before it. NULL columns keep their fixed slot (zeros) for the same reason.

## Edge cases
- Empty string vs NULL: different (bitmap bit), both round-trip.
- `INT64_MIN` / `INT64_MAX` round-trip (bytes, not text).
- NUL bytes in strings are refused: index keys pad strings with 0x00 (see `key_codec.h.md`).
- `DecodeRow` checks lengths and offsets and throws on malformed bytes instead of reading out of range.

## What breaks if removed
- Without `Validate` before `EncodeRow`, a 300-byte string in VARCHAR(16) would be stored and then
  overflow its index key.
- Without the NUL check, `'a'` and `'a\0'` would get the same index key: a UNIQUE index would refuse a
  legitimately different value, or a range scan would return the wrong rows.

## C++ notes
- `static` factory functions returning by value (`Column::Integer(...)`): named constructors.
- `std::optional<std::size_t>` for "maybe a position" instead of -1.
