# `tests/fakes.py`

Stand-ins for the two models, so that tests need no download of 220 MB.

- **`FirstLetterEmbedder`** counts first letters. That is a very poor embedding, but it has the right form: 384 numbers, similar texts are similar, and always the same result.
- **`SameWordsReranker`** counts common words.

- **`ScriptedLLM`** (M5) plays back a list: a text is an answer, an error is raised, and a number is a waiting time. It remembers the questions it got.
- **`answer(...)`** builds a correct answer and lets a test change one thing.

They test the *plumbing*: is something saved, found and returned? They cannot test whether the results are *good*. That is what `eval/retrieval.py` is for.
