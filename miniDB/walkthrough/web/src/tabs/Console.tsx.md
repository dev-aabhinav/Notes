# Walkthrough: `web/src/tabs/Console.tsx` (M8)

**Library analogy.** The enquiry counter: a slip to write your question on, example questions pinned to the wall,
the answer as a table, and when the slip has a mistake, the clerk points at the exact word.

- **Schema list**: shared tables (read-only) and yours, from `/api/tables`, each expandable to columns and indexes.
  Refreshed after statements that change tables or rows.
- **Editor**: a textarea; Ctrl/Cmd+Enter runs. Example buttons cover a lookup, a composite-index plan, a join,
  `EXPLAIN ANALYZE`, creating your own table, inserting, a transaction.
- **Result**: the message tag, engine time, truncation notice, the plan, the rows (`NULL` in italics, numbers
  right-aligned); an SQL error shows the message and `caretFor` draws the line with a `^` under the column.
- **Transaction badge**: from `in_transaction`, so a forgotten `BEGIN` is visible.
- Recent statements: the last 10, in a select.
- `aria-live="polite"`: screen readers announce new results; errors have `role="alert"`.

## React features
- **Controlled inputs** (`value` + `onChange`): React state is the single source of the editor's text.
- **`useCallback`**: keeps `loadTables` the same function between renders, so the effect that calls it runs once.
- Lists rendered with `map` and a `key` per item.
