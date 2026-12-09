# Walkthrough: `engine/include/minidb/key_codec.h` (M5)

**Library analogy.** Filing cards so that a clerk who only compares letters left to right (and knows
nothing about numbers or blanks) still files them in the right order: write "blank" as a mark that
sorts first, write numbers with leading zeros, pad short titles with spaces that sort before any
letter, and add the shelf mark at the end so two cards with the same title still differ.

## The problem
The B+ tree compares keys with `memcmp` (bytes, unsigned, left to right). Index values are SQL
values: possibly NULL, signed integers, strings of different lengths, several columns, duplicates.

## The encoding (`IndexKeyCodec::Encode`)

```mermaid
flowchart LR
    F["flag<br/>0x00 NULL / 0x01"] --> P["payload<br/>INTEGER: 8 bytes BE, sign flipped<br/>VARCHAR(n): n bytes, 0x00 padded"] --> N["... next key column ..."] --> S["suffix 8 bytes<br/>RID, or zeros if UNIQUE"]
```

Why each piece:
- **Flag first**: 0x00 < 0x01, so NULL sorts before every value, and two NULLs compare equal up to here.
- **Big-endian**: the most significant byte first, so memcmp compares the high bytes first, like a human.
- **Sign bit flipped**: in two's complement, -1 is `FF..FF` (would sort last). Flipping the top bit maps
  `INT64_MIN .. -1 .. 0 .. INT64_MAX` to `00.. .. 7F.. 80.. .. FF..`: memcmp order = numeric order.
- **Zero padding**: "ab" -> "ab\0\0", "abc" -> "abc\0". First difference at byte 3: 0x00 < 'c', so
  "ab" < "abc", as string order says. Breaks if a string contains 0x00, hence the NUL ban.
- **Fixed width per column**: the next column always starts at the same byte, so column 2 is only
  compared when column 1 is equal (lexicographic order on the tuple).
- **Suffix**: makes duplicates distinct (non-unique: RID) or identical (UNIQUE: zeros) - the tree's
  own "key already exists" becomes the uniqueness check. NULL in a UNIQUE key gets the RID anyway,
  because SQL allows many NULLs in a UNIQUE column.

## Range bounds
`LowerBound(values)` = encoded prefix + 0x00...; `UpperBound(values)` = prefix + 0xFF....
Every key starting with that prefix lies between them. Example, index on (city, age):
`[Lower({'pune'}), Upper({'pune'})]` holds every row in pune, ordered by age, then RID.

## Size
`KeySize = sum(1 + 8 or 1 + n) + 8`, at most 256 (the tree's `kMaxKeySize`). One VARCHAR(200)
column: 209 bytes. Two VARCHAR(200): 418, refused.

## Edge cases (all tested in `schema_test.cpp`)
- The order property is checked on 400 random rows against `CompareValues`, including extremes,
  empty strings, strings that are prefixes of others, and bytes >= 0x80.
- A mutation that pads with 0x7F instead of 0x00 makes that test fail.

## What breaks if removed
- No sign flip: every negative number sorts after every positive one; `WHERE age BETWEEN -5 AND 5`
  would return nothing.
- No suffix in a non-unique index: the second row with the same city would be refused as a duplicate.
- Zeros suffix for NULLs in UNIQUE: two rows with NULL email would conflict.

## M7 changes: `Decode`
The inverse of `Encode`, for the dashboard's tree view: key bytes -> column values, plus the RID suffix
(`std::nullopt` for a UNIQUE index, whose suffix is zeros). Range-bound keys (filled with 0x00 / 0xFF)
decode to meaningless values; the tree only stores real keys, so the view never sees them.
