# Walkthrough: `engine/tests/schema_test.cpp` (M5)

- Schema text round-trip, invalid schemas, `Validate` messages (each one checked word for word, since
  users will see them), row round-trips with NULLs / empty strings / INT64 extremes, the exact encoded
  size (25 + string bytes), malformed bytes detected, `CompareValues` order (NULL first, byte order).
- **Index key property test**: 400 random rows (NULLs, extremes, prefixes, bytes >= 0x80) x 400:
  `memcmp(encoded) < 0` exactly when `(values..., RID)` compares smaller. This one test is what makes
  the whole index design trustworthy; mutating the padding byte breaks it.
- UNIQUE keys collide except with NULL; prefix bounds bracket exactly the matching keys; invalid
  indexes (too wide, repeated, out of range) rejected.
