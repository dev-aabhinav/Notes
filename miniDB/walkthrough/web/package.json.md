# Walkthrough: `web/package.json` (M8)

**Library analogy.** The order form for the reading room's furniture: exactly which models and sizes, so every
new branch gets the same room.

- `"type": "module"`: files use `import` / `export` (ES modules), not Node's older `require`.
- **Scripts**: `dev` (Vite dev server with hot reload), `build` (`tsc --noEmit` type-checks without producing
  files, then `vite build` bundles), `test` (Vitest once), `e2e` (Playwright).
- **Exact versions** (no `^`): an upgrade is a deliberate commit, never a surprise. `package-lock.json` pins
  every indirect dependency too (and was checked to point only at the public npm registry).
- Dependencies (shipped to the browser): React 18.3 (ADR 0009 chose 18; 19 exists), `d3-hierarchy` (tree
  layout only, not all of D3), Recharts 3 (2.x is no longer maintained; 3.x supports React 18).
- Dev dependencies (build and test only): TypeScript 5.9, Vite 7, Vitest 4, Playwright 1.63 (pinned to the
  version whose Chromium is installed in the development container), type definitions.

**What breaks if versions float:** a minor release of a dependency can change behaviour; CI on Monday would differ
from CI on Friday with no code change.
