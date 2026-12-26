# `agent/budget.py`

The cashier. Nobody gets to the expensive specialist without passing here.

**`MeteredLLM.ask`** is the only place that calls the model. In this order:

1. **Fingerprint of the question** (`prompt_hash`): model, rules, evidence and form together. If anything changes, it is another question.
2. **`pg_advisory_xact_lock`**: one at a time, please. *Without it*, two incidents could look at the budget in the same moment, both see enough for one call, and both spend it. This is called a **race condition**. PostgreSQL releases the lock at the end of the transaction, also after a crash.
3. **Asked before?** Then take the old answer (**cache**). This helps when the service crashed halfway and starts again.
4. **Enough money?** We compare with the highest possible price: two characters for each token (usually it is three or four) and the longest possible answer.
5. **Book the highest price now.** Like the deposit in a hotel. If we give up after 30 seconds, the provider may still charge us, and we would never hear how much. *Without the booking*, every call that was given up would look free.
6. **Ask**, and then write down the real price.

**`finish(..., error=...)`** records only the kind of error, because the text can contain parts of the question.

**`BudgetExceeded`** is not repeated by the graph: a second later there is no more money. The person on call reads "The budget for the language model is used up" and still gets the evidence.

**What is not here:** the full prompt. It can be built again from the incident, and the hash proves that it is the same.
