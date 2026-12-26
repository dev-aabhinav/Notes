# `app/migrations/004_verification.sql`

- **`ALTER TABLE ... DEFAULT '[]'`**: old diagnoses get an empty list. *Without the default*, the change would fail as soon as one diagnosis exists.
- **`llm_calls`** is the audit log. An **audit log** answers later: who asked what, when, and what did it cost?
- **`response`** is empty while a call runs, and stays empty if it was given up. So such calls can be counted.
- **`cost_usd NOT NULL`**: there is always a price, first the highest possible one.
- **The two indexes** are for the two questions that every call asks: "asked before?" and "how much in the last 24 hours?"
