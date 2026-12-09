# Walkthrough: `engine/include/minidb/sql/lexer.h` (M6)

**Library analogy.** Before a clerk reads a request slip, they split it into words and mark where each
word sits on the slip, so they can later say "the word in line 1, column 27 makes no sense".

## What it does
`Tokenize(text)` -> `std::vector<Token>` ending with `kEnd`. Token kinds: identifier/keyword (lowercased),
integer, string, symbol, end. Each token stores `line` and `column` (1-based).

| Input | Token |
|---|---|
| `SeLeCt` | ident `select` (keywords are identifiers the parser recognises) |
| `'it''s'` | string `it's` |
| `<>` | symbol `!=` (one spelling) |
| `-- comment` | skipped to end of line |
| `99999999999999999999` | SqlError "integer literal too large" |

`SqlError(message, line, column)`: `what()` = "message at line L, column C"; `Line()` / `Column()` for the
dashboard to underline the spot.

## Edge cases
- `9223372036854775808` (2^63) is accepted by the lexer (it may follow a minus: INT64_MIN) and rejected
  by the parser if it does not.
- `12abc` is an error, not "12" then "abc".
- Positions count lines and columns as the user sees them (newline resets the column).

## C++ notes
- `std::string_view` input: no copy of the query text.
- Overflow check before multiplying: `value > (limit - digit) / 10` (never let it overflow, then check).
