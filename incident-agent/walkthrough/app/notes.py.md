# `app/notes.py`

Turns a closed patient file into a case that the next doctor can look up.

- **`as_text`** removes secrets, because people paste log lines. It also removes `#` at the start of a line. The search cuts a document at its `## ` headings, so a pasted heading would tear the note apart.
- **`write_note`** builds the same form as the files in `past_incidents/`: what happened, real cause, what helped.

**Where is the agent's diagnosis?** Not in here, on purpose. Imagine that the agent is wrong and its answer becomes a past case. Next time it finds this case, feels confirmed and is wrong again, but now with a source. So only what a *person* wrote is remembered.

**The box "Let the agent learn from this"** can be switched off. In M8 we break the system on purpose to test the agent. If those incidents became notes with the true cause, the agent would read the answers to its own exam.
