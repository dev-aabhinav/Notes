# `tests/fakes.py`

Stand-ins for the models, so that tests need no download.

- **`FirstLetterEmbedder`** counts first letters. That is a very poor embedding, but it has the right form: 384 numbers, similar texts are similar, and always the same result.
- **`SameWordsReranker`** counts common words.

- **`ScriptedLLM`** (M5) plays back a list: a text is an answer, an error is raised, and a number is a waiting time. It remembers the questions it got.
- **`answer(...)`** builds a correct answer and lets a test change one thing.

- **`TrustingEntailment`** (M6) accepts every claim without the word "invented".

- **`SilentChat`** (M7) keeps the messages, and can fail first.

They test the *plumbing*: is something saved, found and returned? They cannot test whether the results are *good*. That is what `eval/retrieval.py` is for.
