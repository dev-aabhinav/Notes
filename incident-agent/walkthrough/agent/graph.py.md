# `agent/graph.py`

The doctor's round, step by step. The most important file of M5.

## LangGraph in one minute
- A **graph** is a drawing of steps (**nodes**) and arrows (**edges**).
- The **state** is the patient's file that goes from step to step. A node gets the whole state and returns only what it changes. LangGraph puts it into the file.
- A **conditional edge** is an arrow with a question: a function looks at the state and names the next node.
- `compile()` checks the drawing, and `ainvoke(state)` runs it.
- A **checkpoint** is a saved copy of the state after every step, so a run can continue where it stopped. We do **not** use it (ADR 0028): our tables already hold each result, and starting again takes seconds.

You could write all this as five function calls in a row. What LangGraph saves us is the code for time limits, repeats and fallbacks.

## `TIMEOUTS` and `ATTEMPTS`
The time budget. 15 + 15 + 2×30 + 10 + 3×5 + 3×5 + 3×5 = 145 seconds in the worst case. A test calculates it, so nobody can raise one number without noticing.

## `State`
A `dataclass` with types. If a step reads `state.documnts`, the type checker complains before anything runs.

**`diagnosis` starts as "unknown".** So there is always a valid diagnosis, whatever happens. *Without this*, report would sometimes have nothing to save.

## `after_retrieve`
The only decision in the graph. If no source answered, the LLM is skipped. An LLM without evidence would still write something, and it would sound convincing.

## `Agent.run`
Starts the graph. If even the fallbacks fail (usually because our own database is down), the error is logged. The incident stays marked as unfinished, and the next start of the service tries again.

## `limits`
What each node gets:
- **`timeout`**: LangGraph cancels the node.
- **`retry_policy`**: how often to try, and after which errors.
- **`error_handler`**: what to do when all attempts have failed.

**`(LLMUnavailable, NodeTimeoutError)`**: only these errors are worth a repeat for the diagnosis. A bug in our code would fail again and could cost money twice.

**Trap 1:** LangGraph's `NodeTimeoutError` is *not* a Python `TimeoutError`. My first experiment used `TimeoutError`. No error appeared, and nothing was ever repeated.

## The steps
- **`gather`**: asks the twenty questions, saves the answers and reads them back. So the LLM sees exactly what a person will see later.
- **`retrieve`**: writes the search question and searches (M4).
- **`diagnose`**: asks the LLM and checks the form. A wrong form gets **one** second chance, and the LLM is told what was wrong. Why only one? A model that fails twice will probably fail again, and each attempt costs time and money.
- **`verify`** (M6): runs the claim check in a **thread**. The model computes without a pause. *Without the thread*, the whole service would stand still, and not even the time limit would work. The timeline gets only numbers ("1 of 2 claims") and never the LLM's unchecked words.
- **`recommend`**: one line, because the rules are in `recommend.py` and can be tested alone.
- **`report`**: saves everything.
- **`post`** (M7): sends the message. If the chat is down, the timeline says so, and the incident is still complete.
- **`finish`** (M7): sets the mark "investigated". It comes *after* the message. If the service crashes in between, you may get the message twice. With the other order, you might never get it. This is called **at least once**.

## The fallbacks
`without_evidence`, `no_documents`, `no_diagnosis`, `not_verified` and `not_posted` write into the timeline what failed, and go on.

**`not_verified`** (M6): if the check breaks, nothing is claimed. The other choice would be to show the unchecked diagnosis. This is the question "**fail closed or fail open?**": a door that stays locked in a power cut, or one that opens.

**Trap 2: `Command(goto=...)`.** After an error handler, LangGraph does not follow the arrows in the drawing. It *stops*, without an error. The handler must name the next step. *Without `goto`*, an incident with a failed diagnosis would never get a report, and nobody would see why. I found this with a small experiment before writing the agent.

**`type(error.error).__name__`**: only the kind of error goes into the timeline. Its text can contain addresses or parts of the LLM's answer.
