# `packages/shared/src/health.ts`

## Purpose
Defines the shape of the `/api/health/ready` response **once**, as a Zod
schema, and derives the TypeScript type from it. The API uses the type; the
web app uses the schema to validate what actually arrives.

**Clinic analogy:** the printed form both the receptionist and the patient
use. If the clinic changes the form, both sides get the new version at once.

## Block by block
```ts
export const dependencyStatusSchema = z.enum(['up', 'down']);
export const readinessResponseSchema = z.object({
  status: z.enum(['ok', 'degraded']),
  checks: z.object({ database: dependencyStatusSchema, redis: dependencyStatusSchema }),
});
```
A runtime description: `status` must be exactly `'ok'` or `'degraded'`, and
both checks must be present.

```ts
export type ReadinessResponse = z.infer<typeof readinessResponseSchema>;
```
`z.infer` computes the TypeScript type from the schema:
`{ status: 'ok' | 'degraded'; checks: { database: 'up' | 'down'; redis: 'up' | 'down' } }`.
One source of truth: you can't update the type and forget the validator.

## Why runtime validation on the frontend at all?
TypeScript types disappear at runtime. If the API is an older version, or a
proxy returns an HTML error page, the browser receives something unexpected.
`parse()` turns that into a clear error instead of `undefined` showing up in the UI.

## Related tests
`packages/shared/src/health.test.ts`: accepts a valid body, rejects an
unknown status, rejects a missing check.
