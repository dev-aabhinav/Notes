# `web/src/components/FixList.tsx`

The to-do list, in the order the API sends it (most serious first; ranking in `pipeline.py.md`). Each kind has a short name (`KIND_WORD` is a `Record<Fix["kind"], string>`, so a new kind in the API would be a compile error here). "show claim" calls back into `ReportView` to select that claim. The list does not re-sort or re-word anything: the API's message is the single source of the wording.
