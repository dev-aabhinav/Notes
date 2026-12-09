# Walkthrough: `engine/src/sql/lexer.cpp` (M6)

- `advance()` lambda: moves one character and keeps line/column right (newline -> next line, column 1).
- Loop: skip whitespace and `--` comments; remember where the token starts; then by first character:
  letter/_ -> identifier (lowercased); digit -> integer (unsigned accumulation with an overflow check, up to
  2^63 so `-9223372036854775808` works); `'` -> string (`''` -> `'`); else a symbol (two-character ones
  first: `!= <> <= >=`).
- `Describe()` for messages: `'where'`, `42`, `end of input`.
**C++ notes:** `std::isalpha(static_cast<unsigned char>(c))` - passing a negative `char` to the `<cctype>`
functions is undefined behaviour, hence the cast.
