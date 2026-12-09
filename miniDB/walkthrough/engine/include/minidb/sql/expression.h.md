# Walkthrough: `engine/include/minidb/sql/expression.h` (M6)

**Library analogy.** A checked request form: every field name has been looked up and replaced by "column
3 of the card", and the clerk can now evaluate the condition on any card quickly.

## BoundExpr
Like `Expr`, but `column` is a position in the row, `type` is known, `is_bool` marks conditions, `text`
is the SQL for EXPLAIN. `Clone()` deep-copies (the planner puts copies of predicates in several nodes).

## Three-valued logic (`Evaluate`)
| a | b | a AND b | a OR b |
|---|---|---|---|
| TRUE | UNKNOWN | UNKNOWN | TRUE |
| FALSE | UNKNOWN | FALSE | UNKNOWN |
| UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |

`NOT UNKNOWN = UNKNOWN`; `x = NULL` is UNKNOWN; `IS NULL` is never UNKNOWN. Truth is carried as a
`Value`: 1, 0, or NULL. `IsTrue` keeps a row only on TRUE (WHERE, ON). That is why
`WHERE age != 31` does not return rows with a NULL age.

Arithmetic: `__builtin_add_overflow` etc. detect overflow (C++ signed overflow is undefined behaviour,
so checking after the fact is not allowed); division by zero and `INT64_MIN / -1` are errors.

`Conjuncts` / `AndAll`: split a condition into its AND parts and join them back; the planner works on parts.
