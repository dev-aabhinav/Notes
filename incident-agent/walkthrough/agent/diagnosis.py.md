# `agent/diagnosis.py`

The form that the doctor must fill in.

**Structured output** means that the LLM does not answer with free text but with JSON that follows a **schema**, a description of the fields. Then a program can read it.

- **`Form` with `extra="forbid"`**: an unknown field is an error. *Without it*, a field such as `"command": "..."` would be dropped silently, and we would never learn that the model does strange things.
- **`Claim`**: one statement with the IDs that prove it. **`min_length=1`** means that a claim without evidence cannot exist. This is what makes the claim check possible.
- **`Hypothesis`**: a cause, how sure the model is, its claims and one action.
- **`confidence` is high, medium or low.** "87%" would look like a measurement. It is only a feeling, written as a number.
- **`action` is text, not `Action`.** The schema shows the list to the LLM, but our check here lets any text through. That looks like a hole and is on purpose: one invented action should not throw away a good diagnosis. The list is enforced in `recommend.py`.
- **`max_length`** everywhere, so that a model gone wild cannot fill the database.

**`unknown`** builds an honest empty diagnosis.

**`read_answer`** trusts nothing:
1. Is it JSON with the right fields?
2. If there is no cause, does it say what to look at next?
3. Does every cited ID exist? Models like to invent sources, because sources look good.

**What it does not check:** whether E4 really says what the claim states. "All connections are in use [E4]" passes even if E4 is about memory. `verify/claims.py` checks it.

**`errors(include_input=False)`**: Pydantic normally repeats the wrong input in the message. We send the message back to the LLM and do not want to pay for its own wrong answer again.
