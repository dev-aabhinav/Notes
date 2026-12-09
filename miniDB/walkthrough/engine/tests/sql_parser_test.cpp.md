# Walkthrough: `engine/tests/sql_parser_test.cpp` (M6)

Tokens and positions; each statement kind parsed into the expected AST; precedence checked through
`ToString` (parentheses only where needed); INT64 extremes; every error message checked word for word,
with its line and column; scripts need `;` between statements. (One test failed at first because I had
miscounted the tokens: 13 + END = 14.)
