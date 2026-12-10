# `tsconfig.base.json`

Shared TypeScript settings; each workspace's `tsconfig.json` extends it.

| Option | Meaning | Why |
|---|---|---|
| `module`/`moduleResolution: nodenext` | Resolve imports exactly as Node does | Code that type-checks is code Node can load |
| `noEmit: true` | tsc only checks, writes no `.js` | Node runs `.ts` directly (ADR 0001) |
| `erasableSyntaxOnly` | Ban enums, namespaces, parameter properties | Node can only *delete* types, not generate code |
| `allowImportingTsExtensions` | Allow `import './app.ts'` | Node needs the real file name |
| `verbatimModuleSyntax` | `import type` is removed, `import` kept, as written | Node must know which imports are types only |
| `strict` | All strict checks (null checks, no implicit any…) | Catches most bugs at compile time |
| `noUncheckedIndexedAccess` | `rows[0]` has type `T \| undefined` | Forces handling "no row found", a classic DB bug |
| `skipLibCheck` | Don't type-check `node_modules` `.d.ts` files | Faster; their bugs aren't ours |
| `types: ["node"]` | Include Node's global types | `process`, `setTimeout` etc. |

The web app overrides `module: esnext`, `moduleResolution: bundler`, adds DOM
types and `jsx: react-jsx`, because Vite (not Node) loads its files.
