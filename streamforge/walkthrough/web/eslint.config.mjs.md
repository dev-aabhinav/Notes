# `web/eslint.config.mjs`

ESLint configuration in the "flat config" format (one array of config
objects), unchanged from `create-next-app`.

- `nextVitals` (`eslint-config-next/core-web-vitals`): React, React Hooks and
  Next.js rules, with the ones that hurt page-load performance (Core Web
  Vitals) as errors. Example: using `<img>` instead of Next's `<Image>` warns.
- `nextTs`: TypeScript-aware rules (e.g. no unused variables, no `any` misuse).
- `globalIgnores([...])`: never lint build output (`.next/`, `out/`, `build/`)
  or the generated `next-env.d.ts`.
- `.mjs` = an ES module JavaScript file, so it can use `import`.
