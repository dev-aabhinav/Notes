# `agent/llm.py`

The only door to a language model.

- **`LLM(Protocol)`** describes what a model must be able to do: have a name and answer a question with JSON. The rest of the agent knows only this. So changing the provider means writing one class.
- **`Reply`** includes the number of tokens. `budget.py` calculates the cost from it.
- **`usd_per_million_tokens`, `MAX_OUTPUT_TOKENS`** (M6): the price and the longest answer. Together they give the highest price of a call.
- **`LLMUnavailable`**: each provider has its own errors. Its class will translate them into this one, and the graph knows that a repeat may help.

**`MockLLM`** costs nothing and knows nothing.
- It fills in the form correctly. One claim repeats the first evidence, and one is made up. So you can watch the claim check keep one and remove one.
- **Every text says that it is a mock.** *Otherwise* somebody would see a diagnosis in the demo and believe it. If you show the project before a real model is connected, say this first.
- Its confidence is low, so the recommendation is always "call a person".

**`make_llm`** refuses an unknown provider at the start. Quietly using the mock instead would be worse: you would think that a real model answers.
