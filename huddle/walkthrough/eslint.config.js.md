# `eslint.config.js`: lint rules for the whole repo

## What this file is for

ESLint reads code (without running it) and reports likely bugs. CI fails on any warning (`--max-warnings 0`).

## Block by block

- **Flat config:** the file exports an array of config objects; each applies to the files it
  matches, and later objects override earlier ones. `tseslint.config(...)` is a helper that adds types.
- `{ ignores: [...] }`: never lint build output, dependencies, or benchmark results.
- `js.configs.recommended` + `tseslint.configs.recommended`: standard bug-catching rules
  (unused variables, unreachable code, `any` misuse...).
- **Server block:** `globals.node` declares Node globals (`process`, `Buffer`) so they are not
  reported as undefined.
- **Client block:** `globals.browser` (`window`, `document`) and React rules:
  - `react-hooks/rules-of-hooks`: hooks only at the top level of components. React identifies
    each `useState` by its call **order**; calling one inside an `if` would shift the order between
    renders and mix up state.
  - `react-hooks/exhaustive-deps`: warns when an effect reads a value not listed in its dependency
    array; otherwise the effect keeps using a stale old value.
  - `react-refresh/only-export-components`: Fast Refresh only works when a file exports components.
- **Unused vars rule:** errors on unused variables **except** names starting with `_` (like
  `_req`, `_next`), the convention for "intentionally unused".
- **`prettier` last:** turns off ESLint's formatting rules so ESLint (bugs) and Prettier (layout)
  never fight over the same thing.

## Updated in M6

Node globals now also apply to `e2e/**/*.ts`, `bench/**/*.mts` and root `*.ts` files (the
Playwright configs); `playwright-report/` and `test-results/` are ignored.
