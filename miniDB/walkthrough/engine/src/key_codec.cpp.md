# Walkthrough: `engine/src/key_codec.cpp` (M5)

Read `key_codec.h.md` first (why the encoding sorts correctly).

- Constructor: computes `key_size_ = 8 + sum(1 + payload)` and rejects empty, out-of-range, repeated
  columns and keys over 256 bytes, so every later `Encode` is guaranteed to fit the tree.
- `AppendColumn`: NULL -> `0x00` + zeros; value -> `0x01` + `EncodeInt64Key` or the string padded with
  `'\0'`. Type mismatches throw (caller bug).
- `Encode(row, rid)`: columns in index order, then `EncodeInt64Key(rid.Pack())` unless the index is
  UNIQUE and no key column is NULL (then 8 zero bytes).
- `Prefix` / `LowerBound` / `UpperBound`: the encoded prefix, filled with `0x00` or `0xFF` up to
  `key_size_`.

Edge case: bounds on a PREFIX of the columns (`{city}` on an index (city, age)) fill the remaining
columns AND the suffix with 0x00/0xFF, so the range covers every age and every RID.

## M7 changes: `Decode` (line 108)
Walks the same layout `Encode` writes:
```
[present?][payload: 8 bytes int (sign-flipped big-endian) | n bytes string, zero-padded]  per column
[RID suffix: 8 bytes, zeros for UNIQUE]
```
- Absent column (flag byte 0): `NULL`, and the payload bytes are skipped.
- Integers: `DecodeInt64Key` undoes the sign flip and byte order.
- Strings: the padding starts at the first NUL. That is unambiguous only because stored strings can never
  contain a NUL byte (`Schema` validation refuses them, `schema.cpp` line 181). Without that rule, `'ab'`
  and `'ab\0'` would encode to the same key.
- `key.at(pos)` (bounds-checked) is used for the flag byte, so a short or corrupt key throws instead of
  reading past the end.
Test: `IndexKeyCodecTest.DecodeIsTheInverseOfEncode` in `schema_test.cpp` (composite key with a negative
integer, NULL, empty string, UNIQUE suffix).
