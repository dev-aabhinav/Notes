# `groundcheck/text.py`: sentence splitter and word tokenizer

## What this file is for
**Analogy.** The junior on the desk who goes through a draft with a ruler, drawing a line after every sentence so each one can be checked on its own.

**Technical.** `split_sentences(text) -> list[Span]` (rule-based, no ML, no dependencies) and `word_tokens(text)` (lowercase alphanumeric tokens). In M1 the splitter defines the RAGTruth sentence examples (then frozen in manifests). In M2 it becomes the claim-extraction baseline and fallback.

## Concepts
- **Regular expressions (regex):** a mini-language for text patterns. `[.!?]` matches one of those characters; `[\"')\]]*` matches zero or more closing quotes/brackets; `(?=\s)` is a *lookahead*: "followed by whitespace", without consuming it. `re.compile` builds the pattern once at import time instead of on every call.
- **Why rules and not a library (spaCy/NLTK):** see ADR 0008. Rules are transparent, instant and good enough for a baseline; M2 measures how good.

## Block by block
- `_ABBREVIATIONS`: words whose trailing period does not end a sentence ("Dr.", "etc.", "U.S."), stored lowercase without the final period. A `frozenset` is an immutable set, safe as a module-level constant.
- `_END`: the sentence-end pattern described above.
- `_is_abbreviation(text, period_index)`: walks back from the period to the start of its word, strips opening brackets/quotes, and returns True for a single letter (initials like "J.") or a known abbreviation.
- `_is_list_marker(line, piece_start, period_index)`: True if everything from the start of the current piece to the period is digits, as in "1. Sand the wall". **Added after a test failed:** the first version split "1." off as its own sentence. RAGTruth QA answers are full of numbered lists, so I fixed it and rebuilt the RAGTruth manifests before recording any results. Dropped fragments in the test set fell from 546 to 279.
- `split_sentences(text)`:
  1. `text.splitlines(keepends=True)`: process line by line, keeping the newline characters so offsets stay exact. Every line break ends a sentence (lists and headings are one item per line).
  2. Inside a line, each `_END` match is a candidate end, skipped if it is an abbreviation or a list marker.
  3. `_add_trimmed` turns the piece into a `Span` *without surrounding whitespace* and skips empty pieces.
  `line_start` tracks where the current line begins in the whole text, so spans are offsets into the original text.
- Decimal numbers ("2.5 dollars") are safe automatically: the period is followed by a digit, not whitespace.
- `word_tokens`: `[a-z0-9]+` on lowercased text, so "U.S." → ["u", "s"] and "Wi-Fi" → ["wi", "fi"]. That last one matters: it is why word overlap misses `WiFi` vs `Wi-Fi` (an error-analysis finding).

## Tests (`tests/test_text.py`)
| Case | Test |
|---|---|
| . ! ? and multiple spaces | `test_splits_on_terminal_punctuation` |
| Dr., U.S., initials, etc. | `test_abbreviations_and_initials_do_not_split` (parametrised) |
| Newlines, list markers, trimming | `test_newlines_always_split_and_spans_are_trimmed` |
| Closing quote after a period | `test_closing_quote_stays_with_its_sentence` |
| Decimal point | `test_number_with_decimal_point_is_not_split` |
| Empty or whitespace-only text | `test_empty_and_whitespace_only_text` |
| Offsets are exact | `test_spans_point_into_the_original_text` |
| Tokenizer | `test_word_tokens_lowercase_and_split_punctuation` |

## Known weaknesses
"He arrived at 5 p.m. Then…" will not split after "p.m." (an abbreviation at a real sentence end). Sentences without terminal punctuation on one line are merged. Both are acceptable for a baseline.

## M2 changes: shared word helpers
`STOPWORDS`, `content_words`, `MIN_CLAIM_WORDS = 4` and `is_claim_like` moved here from `verifiers/word_overlap.py` and `datasets/ragtruth.py`. Three stages need the *same* definitions:
- the word-overlap verifier;
- the RAGTruth manifest builder, which drops fragments;
- the claim extractors and the extraction metric.

If each kept its own copy, they could drift apart silently. After the move, the manifests were rebuilt and came out byte-identical (no `git diff`), which proves behaviour did not change.

- `content_words(text)`: the set of tokens that are not stopwords.
- `is_claim_like(text)`: at least 4 word tokens and not a heading ending in `:`. It drops "Sure!" and "Here is a summary:", but keeps "Unable to answer based on given passages." (6 words). That is a measured weakness of the rule-based extractor (check-worthy precision 0.897 on test).


## M8 change: `has_words`
`has_words(text)` is true when the text has at least two runs of two or more ASCII letters.
- `"He was 71."` → true.
- `'"WiFi": "free",'` → true.
- `"{"`, `"},"`, `"| 3 | 4 |"` → false.
- `"Ok."` → false: one word is not enough.

The rule is deliberately crude and English-first, like the rest of the module. It is used only by `EvidenceSelector(skip_wordless=True)` (ADR 0034).
