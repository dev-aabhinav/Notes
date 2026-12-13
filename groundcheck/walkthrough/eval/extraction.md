# `eval/extraction/`: the hand-labelled claim gold set

## What this is
**Analogy.** Before judging the two underliners, the editor-in-chief takes 18 old drafts and does the underlining *herself*, following a written style guide. The juniors' work is then compared against hers. She wrote the style guide before seeing anyone's underlines.

**Technical.** `gold.jsonl` holds 18 RAGTruth answers:
- 6 per task (QA, Summary, Data2txt), split 2 dev / 4 test per task;
- each sentence has a list of gold atomic claims, and an empty list means "not check-worthy".

| Split | Answers | Sentences | Gold claims | Check-worthy sentences |
|---|---|---|---|---|
| dev | 6 | 53 | 103 | 45 |
| test | 12 | 96 | 190 | 78 |

## Files
- `gold.jsonl` holds one object per answer: `answer_id`, `task`, `split`, `answer` (the full text, allowed under RAGTruth's MIT licence), and `sentences` (`start`, `end`, `claims`).
- `GUIDELINES.md` holds the annotation rules: atomic, self-contained, faithful, skip, and procedures as statements. It also lists the exceptions (kept as one claim):
  - alternatives joined by "or";
  - a time range shared by several days;
  - the ingredients of one recipe step.

  It ends with the judgement calls that were made.
- `README.md` covers source, licence and caveats.

## Honest status — read this
- **I (Claude, your coding assistant) drafted these gold labels**, following the guidelines and before running any extractor on these answers. They are a *single-annotator draft*. The public README says "single annotator, not independently reviewed". It does not name who labelled them.
- **Your job:** review them. Open `eval/extraction/gold.jsonl` (or run `uv run python eval/sample_extraction.py` to get the empty template and compare). Then either fix claims you disagree with, or tell me which ones to fix.

  If you change labels after the test runs, the test numbers must be re-run and the change noted. Never silently.
- A second annotator plus an agreement score (for example, the share of gold claims both annotators wrote) would make this much stronger. That is listed as future work.

## Interview angle
"How did you evaluate claim extraction?" I made a small gold set with written guidelines and a frozen dev/test split, and a sampler with a `--check` mode, so the sample cannot change quietly. Every number has a bootstrap interval over answers. I also say plainly that it is small and single-annotator.
