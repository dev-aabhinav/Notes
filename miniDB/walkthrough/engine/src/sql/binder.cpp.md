# Walkthrough: `engine/src/sql/binder.cpp` (M6)

- `BindColumn`: looks the name up in every scope table (respecting the qualifier); 0 matches -> unknown,
  2 -> ambiguous (both names listed). Qualified text (`u.id`) in a join, bare otherwise.
- `Bind`: binds children first, then checks the node's rule (see the header).
- Text for EXPLAIN is rebuilt from the bound children in a join, so columns read as `u.age` there.
- `Rebase`: clones, then walks the copy with an explicit stack (no recursion needed) shifting positions.
