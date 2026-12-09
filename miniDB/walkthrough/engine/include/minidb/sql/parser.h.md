# Walkthrough: `engine/include/minidb/sql/parser.h` (M6)

**Library analogy.** A clerk who reads the slip word by word with a checklist per kind of request: "a
search must say FROM next; then a shelf name; then optionally WHERE..." If a word does not fit, they stop
and say exactly what they expected and what they found.

## Recursive descent
One function per grammar rule (the grammar is in the header). Each function consumes the tokens of its
rule and returns its AST node. Precedence comes from which function calls which:

```mermaid
flowchart TD
    E["expr: OR"] --> A["and_expr: AND"] --> N["not_expr: NOT"] --> P["predicate: = < BETWEEN IS NULL"]
    P --> S["sum: + -"] --> PR["product: * /"] --> U["unary: -"] --> PRIM["primary: literal, column, ( expr )"]
```
`a OR b AND c`: `ParseExpr` reads `a` via `ParseAnd`, sees OR, calls `ParseAnd` for the rest, which
reads `b AND c` as one unit. So AND binds tighter, without any precedence table.

## Errors
`Fail("a table name")` -> "expected a table name, found keyword WHERE at line 1, column 15". Reserved words
cannot be names. A statement must end at `;` or the end; `ParseScript` requires `;` between statements.

## Interview point
Why hand-written rather than a generator (ADR 0006)? Small grammar, readable code, precise messages.
