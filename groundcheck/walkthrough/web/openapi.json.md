# `web/openapi.json` and `web/src/lib/api-schema.ts` (generated)

**Analogy.** The official form template the front desk publishes. The print room makes its layout from that template rather than from memory.

**Technical.**
- FastAPI describes every endpoint and model as an OpenAPI 3 document (also served at `/openapi.json`, and rendered at `/docs`).
- `uv run python -m api.export_openapi` saves it here.
- `npm run gen:types` runs openapi-typescript, which turns each schema into a TypeScript type in `api-schema.ts`. For example `components["schemas"]["Label"]` becomes `"supported" | "contradicted" | "not_enough_info"`.

**Why generate instead of writing interfaces by hand.** One source of truth (the Pydantic models). If someone renames `quote` to `evidence_quote` in Python:
1. the pytest check fails until `openapi.json` is regenerated;
2. regenerating it changes `api-schema.ts`;
3. `tsc` then fails wherever the UI still says `claim.quote`.

The break happens in CI, not on a user's screen.

**The chain of guards:** Pydantic model → `test_openapi_file_matches_the_api` → CI step `npm run gen:types && git diff --exit-code` → `tsc`.

Never edit either file by hand.
