# Walkthrough: `engine/include/minidb/sql/ast.h` (M6)

**Library analogy.** The request slip rewritten as a structured form: "kind of request: search; shelf:
users; condition: age above 30; sort by: name". Names are still words; nobody has checked the shelves yet.

## Shape
- `Expr`: a tree node with a `kind` (literal, column, compare, between, is-null, and/or/not,
  arithmetic, negate), `op`, `literal`, `table`/`column`, children, and its source position.
- One struct per statement: `CreateTableStmt`, `CreateIndexStmt`, `InsertStmt`, `SelectStmt` (items or
  `*` or `COUNT(*)`, `from`, optional `join` + `join_on`, `where`, `order_by`, `limit`), `UpdateStmt`,
  `DeleteStmt`, `BeginStmt`, `CommitStmt`, `RollbackStmt`, `AnalyzeStmt`.
- `Statement { StatementBody body; bool explain, explain_analyze; }` where
  `StatementBody = std::variant<...all of them...>`.

```mermaid
flowchart TD
    S["SelectStmt"] --> F["from: users AS u"]
    S --> J["join: orders AS o, on: u.id = o.user_id"]
    S --> W["where: AND"]
    W --> C1["compare >= : o.amount, 10"]
    W --> C2["compare != : u.city, 'pune'"]
```

## C++ feature: `std::variant`
A type-safe union: a `StatementBody` holds exactly one of the statement structs. `std::holds_alternative<T>(v)`
asks which; `std::get<T>(v)` gets it (throws `std::bad_variant_access` if wrong). Compared with a base
class + virtual functions, each statement stays a plain struct and the session dispatches in one place.

`std::unique_ptr<Expr>` children: each node owns its subtree; destroying the root frees the whole tree.
