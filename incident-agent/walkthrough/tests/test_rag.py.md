# `tests/test_rag.py`

The search without models and without a database.

- **Documents**: the same sections everywhere, and nothing about the two faults without a runbook.
- **Labels**: every name must exist. A typing error in a label would otherwise look like a mistake of the search.
- **`fuse`**: second place in both lists beats first place in one.
- **The question**: a steady value is not mentioned, a rising one is, a silent one is.
- **Recorded incidents** must not contain the name of their fault. If they did, the exam paper would have the answer on it.

**Why no test for good results?** That is a measurement, not a test. A test says yes or no. "28 of 30" belongs in `eval/results/`.
