# `eval/retrieval_labels.py`

The exam questions for the search, with the right answers.

- **`QUESTIONS`**: thirty questions with an answer in the collection, as a person would type them: some in everyday language ("the login server vanished"), some as error names. I wrote them **before** the first search ran. *Otherwise* I would have written questions that my search can answer.
- **Four questions have no answer** in the collection. They show what the search does when nothing fits: it still returns something.
- **`FAULTS`**: the right documents for each fault, for real incidents.
- For each problem, the runbook *and* the past incident count as right.

This file is in `eval/`, which the agent's code may not import. A test checks that.
