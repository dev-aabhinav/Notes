# Walkthrough: `engine/include/minidb/sql/binder.h` (M6)

**Library analogy.** Checking the form against the shelves: "the shelf `users` exists, it has a column
`age`, `age` holds numbers, so `age > 'x'` makes no sense".

## Scope
The tables of the query in FROM order, each with an offset into the combined row:
`users u` at 0 (4 columns), `orders o` at 4. `o.user_id` -> 4 + 1 = 5.

## Rules (errors are `QueryError` with the position)
- Unknown table / alias / column; a bare column found in both tables is ambiguous ("(u.id, o.id)").
- Compare / BETWEEN: same types (NULL literal fits any). Arithmetic: INTEGER only. AND/OR/NOT: conditions.
- `BindCondition`: WHERE / ON must be a condition ("WHERE needs a condition, found age + 1").

## Helpers for the planner
- `ColumnsUsed`: which positions an expression reads (to know which tables a condition touches).
- `Rebase(e, offset)`: shift positions so a condition on the combined row runs on one table's row
  (pushing `u.city = 'pune'` down into the scan of `users`).
