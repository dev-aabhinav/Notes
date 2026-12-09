# Walkthrough: `engine/src/lock_types.cpp` (M4)

- `ToString` for modes and levels (log lines, dashboard).
- `LocksCompatible`: a `static constexpr bool kMatrix[4][4]` indexed by the enum values
  (`static_cast<int>(mode)`). A table is easier to check against the textbook than nested ifs.
  **C++ feature: `static constexpr` local array**: built at compile time, one copy for the program.
- `LockCovers`: a `switch` over the held mode.
- `LockJoin`: if one covers the other, return the stronger; the only remaining pair is {S, IX} -> X.
- `ResourceId::ToString`: "key 7 of tree 0" / "tree 0".

Tested by `LockTypesTest.CompatibilityMatrix`.
