# `server/src/types/express.d.ts`: adding `req.userId` to Express's types

A `.d.ts` file contains only types. `declare global { namespace Express { interface Request { userId?: string } } }`
uses **declaration merging**: TypeScript merges our `Request` interface into Express's own, so
`req.userId` type-checks everywhere. It's optional (`?`) because public routes never set it.
`export {}` makes the file a module, which `declare global` requires.

Without this file, `req.userId = ...` in `requireAuth.ts` would be a compile error.
