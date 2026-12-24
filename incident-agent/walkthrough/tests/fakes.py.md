# `tests/fakes.py`

Stand-ins for the two models, so that tests need no download of 220 MB.

- **`FirstLetterEmbedder`** counts first letters. That is a very poor embedding, but it has the right form: 384 numbers, similar texts are similar, and always the same result.
- **`SameWordsReranker`** counts common words.

They test the *plumbing*: is something saved, found and returned? They cannot test whether the results are *good*. That is what `eval/retrieval.py` is for.
