# Walkthrough: `engine/src/sql/parser.cpp` (M6)

- `Parser` holds the tokens and a position. Helpers: `Peek`, `Next`, `Accept(keyword)`, `Expect`,
  `ExpectName` (rejects reserved words), `Fail(expected)` (`[[noreturn]]`: always throws).
- Statement functions follow the header's grammar one to one.
- `ParseUnary`: `-` followed by an integer literal folds into one literal (that is how INT64_MIN is written).
- Binary nodes take the position of their LEFT operand (`StartAtFirstChild`), so "WHERE needs a condition,
  found age + 1" points at `age`.
- `Expr::ToString`: parentheses only where precedence requires (and for a right operand of equal
  precedence in arithmetic: `a - (b - c)`).
- `Parse` requires the input to end after one statement; `ParseScript` requires `;` between statements.
**C++ feature: `[[noreturn]]`** tells the compiler (and reader) the function never returns, so a function
returning a value may end with `Fail(...)` without a "missing return" warning.

## M7 changes
- `drop` becomes a reserved word, so it cannot be a table or column name.
- Line 121: `DROP TABLE name`. Nothing else (no `IF EXISTS`, no CASCADE).
- The "expected a statement (...)" message lists DROP. `sql_parser_test` now uses `TRUNCATE` as its
  example of an unknown statement, since DROP is known.
