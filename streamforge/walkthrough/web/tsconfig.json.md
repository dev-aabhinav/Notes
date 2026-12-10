# `web/tsconfig.json`

TypeScript compiler settings, taken unchanged from the `create-next-app`
template. Next.js compiles the code itself (with SWC/Turbopack); this file
drives type checking (`tsc --noEmit`) and editor support.

| Option | Meaning / why |
|---|---|
| `"strict": true` | All strict checks on: `null`/`undefined` must be handled, no implicit `any`. The main reason to use TypeScript at all. |
| `"noEmit": true` | `tsc` only checks types; Next.js produces the JavaScript. |
| `"target": "ES2017"`, `"lib": ["dom", "dom.iterable", "esnext"]` | Which JavaScript features and browser APIs the types know about. |
| `"module": "esnext"`, `"moduleResolution": "bundler"` | Use `import`/`export`, resolve them the way modern bundlers do. |
| `"jsx": "react-jsx"` | Understand JSX (`<div>`) using React's automatic runtime: no `import React` needed in each file. |
| `"isolatedModules": true` | Every file must compile on its own; required by fast per-file compilers like SWC. |
| `"incremental": true` | Cache type-check results between runs (`*.tsbuildinfo`, gitignored). |
| `"skipLibCheck": true` | Do not type-check `node_modules` declarations: faster, and their errors are not ours to fix. |
| `"allowJs": true`, `"esModuleInterop": true`, `"resolveJsonModule": true` | Allow `.js` files, smooth imports of CommonJS packages, and `import data from "./x.json"`. |
| `"plugins": [{"name": "next"}]` | Editor plugin with Next.js-specific checks. |
| `"paths": {"@/*": ["./*"]}` | `import x from "@/app/..."` instead of `../../../`. |
| `include` | Our TS files plus types Next generates in `.next/types` and `next-env.d.ts`. |
