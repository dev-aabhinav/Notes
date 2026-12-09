# Walkthrough: `engine/src/sql/expression.cpp` (M6)

- `Evaluate` is one `switch` on the node kind; AND/OR short-circuit on FALSE/TRUE but still respect
  UNKNOWN; BETWEEN = (v >= lo) AND (v <= hi) with three-valued AND.
- Arithmetic: `__builtin_add_overflow(a, b, &r)` returns true on overflow (GCC/Clang builtin; standard
  C++ has no checked arithmetic). Division truncates toward zero (as in SQL and C++).
- `Conjuncts` recurses through AND; `AndAll` rebuilds an AND chain with readable text.
