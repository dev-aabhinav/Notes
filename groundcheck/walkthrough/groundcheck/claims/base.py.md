# `groundcheck/claims/base.py`: sentence units and the extractor interface

## What this file is for
**Analogy.** Before anyone underlines anything, the draft is cut into numbered sentence strips. Any footnote that fell onto its own strip is taped back to the sentence before it. Both underliners, the quick junior and the careful senior, work from the same strips. That is how every underline can be traced back to an exact place in the draft.

**Technical.** `sentence_units(answer)` is the shared first step of both extractors. `ExtractionResult` and `ClaimExtractor` define what an extractor returns and how it is called.

## Block by block

### `class SentenceUnit`
- `span`: where the sentence sits in the original answer, *including* its markers. That is the range the UI will highlight.
- `text`: the sentence *without* markers. This is what the LLM sees and what becomes the rule-based claim text.
- `cited_source_ids`: from `find_citations`.

### `sentence_units(answer)`
- It uses the M1 splitter `split_sentences` (see `text.py.md`). The splitter treats `"Glue is safe. [1]"` as two pieces, because the full stop ends a sentence.
- **The merge:** if a piece is citation-only *and* a previous unit exists, the code builds a new copy of the previous unit:
  - its span is extended to the end of the marker piece (`Span(start=previous.start, end=span.end)`);
  - its ids are extended with any new ones, again order-preserving without duplicates;
  - `model_copy(update=...)` is how you "edit" a frozen Pydantic model: you get a new object, and the old one is never changed.
- `continue` skips adding the marker piece as its own unit.
- A citation-only piece at the very *start* of an answer has no previous unit. It becomes a unit with empty text, and the rule-based filter then drops it as not claim-like.

### `class ExtractionResult`
- `claims`: a tuple of `Claim` (from `schemas.py`).
- `extractor`: which extractor *actually* produced the claims. When the LLM extractor falls back, this says `"rule_based"`, which keeps run records honest.
- `cost_usd`: money spent, including on failed attempts.
- `fallback_reason`: `None` normally, or a short reason ("llm error: …").
- `invalid_items`: how many LLM items were dropped. This is a quality signal to watch in M8.

### `class ClaimExtractor(Protocol)`
It requires a `name`, a `version` and `extract(answer) -> ExtractionResult`. The evaluation script and the factory accept anything with this shape, the same pattern as the `Verifier` protocol from M1.

## Tests
`test_trailing_citation_markers_merge_into_previous_sentence` checks two things:
- the sentence span grows to cover `"[2][3]"`;
- the ids become `("2", "3")`.

## M6 change: a marker after the full stop belongs to the sentence before
**The bug.** In "The cafe is in Paris. [1] It serves pizza. [2]", the sentence splitter cuts after "Paris." because the marker comes *after* the full stop. The next piece then starts with "[1]", so citation 1 was attached to "It serves pizza." and the first sentence had no citation. That produced wrong `wrong_source` and `uncited` statuses.

**How it was found.** By the M6 pipeline tests, not by the extraction benchmark: no gold answer happens to use this pattern. The extraction dev numbers were re-run and are unchanged (0.466 / 0.511 / 0.957 / 1.000).

**The fix.** In `sentence_units`, if a piece starts with markers (`leading_citations_end`, in `citations.py`) and there is a previous unit, the markers move to the previous unit, which `_with_markers` stretches to cover them. The rest of the piece becomes its own sentence, with its span starting after the markers and any spaces. The old "citation-only piece" merge now uses the same `_with_markers` helper (one implementation, not two).

**Versions bumped.** `RuleBasedExtractor.version` and `LLMClaimExtractor.version` went from "1" to "2", with a comment, so results produced by the old behaviour can be told apart from new ones.

**Test.** `test_marker_after_full_stop_mid_paragraph_belongs_to_the_sentence_before`.
