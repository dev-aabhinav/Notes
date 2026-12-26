# `tests/integration/test_search.py`

The search index with a real PostgreSQL. Run it with `pytest -m db`.

- **One matching word is enough.** I had no test for this at first. I changed OR to AND on purpose, and all tests still passed, although the word search then finds nothing for a real incident. Now this test fails. That is why we break things deliberately: a test that never fails proves nothing.
- **Whole documents, once each**: found by a section, returned in full.
- **The index follows the files**: unchanged files are skipped, changed ones replaced, deleted ones removed, and a document that did not come from a file stays.

`in_database` (in `conftest.py`) creates an empty database and gives it to the inner function `work`.
