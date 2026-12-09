# Walkthrough: `engine/src/schema.cpp` (M5)

Read `schema.h.md` first (types and the row format).

- `IsIdentifier`: `[a-z_][a-z0-9_]*`, at most 64 chars. Lowercase only: the M6 parser lowercases
  unquoted identifiers, so the catalog never has to compare case-insensitively.
- `CompareValues`: NULL handling first (`(a null ? 0 : 1) - (b null ? 0 : 1)` gives -1/0/1), then
  per type. Strings use `std::string::compare`, which compares as `unsigned char` (like memcmp): 'Z'
  (0x5A) < 'a' (0x61), and 0xC3 (first byte of 'é' in UTF-8) > 'z'. Byte order, not alphabetical
  order: stated in the tests so nobody is surprised.
- `Schema::Schema`: every rule checked in one place, `std::invalid_argument` with a readable message.
- `Schema::Parse`: splits on commas, reads `name TYPE [NOT NULL]` with `std::istringstream`; strict,
  because it only reads what `ToString` wrote (the catalog); the SQL parser is M6.
- `EncodeRow`: `Validate` first; the fixed part is a zeroed `std::string`, filled in column order;
  each string is appended at the end and its (offset, length) written into its fixed slot.
  INTEGERs little-endian (the machine's order; only index keys need big-endian).
- `DecodeRow`: bounds-checks every read: the fixed part must be present, a string's
  `offset + length` must lie inside the bytes and `length <= n`. Throws `std::runtime_error` - a
  stored row is checked, never trusted.

**C++ feature: `std::istringstream`** - reads whitespace-separated words from a string with `>>`.

What breaks if removed: the bounds checks in `DecodeRow` (a corrupted page would read out of range;
`MalformedRowBytesAreDetected` would crash instead of throwing).
