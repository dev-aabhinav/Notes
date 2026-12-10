# `eslint.config.js`

**ESLint** finds likely bugs and bad patterns without running code. This is the
"flat config" format: an array of rule sets applied in order.

- `ignores`: never lint `node_modules`, `dist`, `coverage`.
- `js.configs.recommended` + `tseslint.configs.recommended`: the standard rule sets
  for JavaScript and TypeScript.
- `globals.node` / `globals.browser`: tells ESLint which globals exist
  (`process` on the backend, `document` in the web app).
- `no-unused-vars` with `^_` ignored: unused variables are errors, except ones
  starting with `_`, used for required-but-unused parameters like the 4th
  argument of an Express error handler.
- `consistent-type-imports`: forces `import type { X }` for type-only imports,
  which pairs with `verbatimModuleSyntax` so Node knows what to strip.

CI fails on any lint error.
