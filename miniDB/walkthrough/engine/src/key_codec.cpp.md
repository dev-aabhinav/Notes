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
