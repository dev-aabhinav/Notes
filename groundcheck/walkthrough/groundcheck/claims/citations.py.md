# `groundcheck/claims/citations.py`: citation markers

## What this file is for
**Analogy.** Reporters write little footnote numbers such as "[1]" after a sentence. Before underlining the statement, the desk copies down which footnotes it carries, then rubs them out of the underlined text, because "[1]" is not part of the claim.

**Technical.** Three pure functions over strings: find cited ids, strip markers, and detect a piece that is only markers. The ids are used by the citation check in M5 ("does the *cited* source support the claim?").

## Block by block

### The regular expression `_MARKER = re.compile(r"\[(\d+(?:\s*,\s*\d+)*)\]")`
Read it left to right:
- `\[`: a literal `[` (escaped, because `[` normally starts a character class).
- `(`: start capture group 1, the part we keep.
  - `\d+`: one or more digits, such as `1` or `12`.
  - `(?:\s*,\s*\d+)*`: zero or more extra numbers, each preceded by a comma with optional spaces. `(?:...)` is a *non-capturing* group: it groups without creating capture group 2.
- `)`: end group 1.
- `\]`: a literal `]`.

It matches `[1]`, `[12]` and `[1, 2]`. It rejects `[sic]`, `[Note]` and `[]`. Numbers only is a deliberate choice: editors' brackets are not citations.

`_SPACE_BEFORE_PUNCT = re.compile(r"\s+([.,;:!?])")` matches whitespace just before punctuation, which is what removing a marker leaves behind ("safe [1]." → "safe ." → "safe.").

### `find_citations(text)`
`finditer` walks every match. `match.group(1)` is `"1, 2"`; split on commas and strip the spaces. An `if number not in ids` check keeps **first-appearance order without duplicates**. A `set` would lose the order, and order matters for display. The function returns a tuple, which is immutable and fits the frozen models.

### `strip_citations(text)`
1. Delete markers.
2. Pull punctuation back onto the word: `\1` in the replacement means "whatever group 1 matched", i.e. the punctuation itself.
3. `" ".join(text.split())` collapses any run of whitespace into one space and trims the ends. This is a common Python idiom.

### `is_citation_only(text)`
True when there is at least one marker *and* nothing remains after stripping markers and trailing punctuation: `"[2][3]."` → `""`. Used by `sentence_units` to re-attach orphaned markers.

## Tests (`tests/test_claims.py`)
- Order and duplicates are handled in `find_citations`.
- Spacing is tidied by `strip_citations`.
- `is_citation_only` is true for `"[1]"` and `"[2][3]."` and false for normal text or `[sic]`.

## M6 change: `leading_citations_end(text)`
`_LEADING = ^(?:\s*\[\d+(?:\s*,\s*\d+)*\])+` matches a run of markers at the very start of a piece ("[1]", "[1][2]", " [1, 2]") and returns its length (0 if none). `sentence_units` uses it to give those markers to the sentence *before* (see "M6 change" in `base.py.md`). Like `_MARKER`, it matches numbers only, so "[Note] ..." is untouched.
