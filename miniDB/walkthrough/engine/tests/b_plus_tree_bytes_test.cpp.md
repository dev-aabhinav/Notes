# Walkthrough: `engine/tests/b_plus_tree_bytes_test.cpp` (M5)

Trees whose keys are not int64: key sizes 2, 16, 24 and 40, keys full of 0x00 and 0xFF bytes.

| Test | What it proves |
|---|---|
| `RandomOpsWithLongKeysMatchStdMap` | 6,000 random inserts/removes, 24-byte keys, nodes of 4: same contents and order as `std::map<std::string, int64>`, every invariant every 200 ops, `Remove` returns the stored value |
| `ScanOrderAndEdgesOfTheKeySpace` | byte order across `00 00`, `00 FF`, `01 00`, `7F FF`, `80 00`, `FF FF`; `Begin(lo)` lands on the first key >= lo; a scan stops after the all-0xFF key |
| `WrongKeySizeIsRejected` | wrong-size keys and key sizes > 256 throw; 0 = as many as fit |
| `AbortWithLongKeysRestoresTheTree` | rollback reads 40-byte keys from OP_END records; tree exact after abort and after reopen (key size read from the header page) |

Why `std::map<std::string, ...>` is a valid model: `std::string` compares as unsigned bytes, exactly memcmp.
