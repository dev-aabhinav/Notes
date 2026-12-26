# `tests/test_agent.py` and `tests/integration/test_agent.py`

**The first file** tests the rules without a database:
- Nine wrong answers, from "Sorry, I cannot help" to an invented E77. Each must be refused *for the right reason*, so the test looks for a word in the message.
- Four actions that are almost right or completely wrong. All become "call a person".
- A log line that tries to close its tag.

**The second file** runs the whole graph with a real PostgreSQL and `ScriptedLLM`, which plays back prepared answers. So we can decide that the model is down, slow or talks nonsense, and see what happens:
- **Four ways to fail, one result:** the cause is unknown, and evidence and documents are still saved. The number of calls is checked as well. A bug in our own code is not repeated.
- **A second chance:** the second question contains the mistake in the first answer.
- **Search broken:** the diagnosis still happens.
- **Report cannot be saved:** three attempts, then the incident stays unfinished.

**`monkeypatch.setitem(graph.TIMEOUTS, "diagnose", 0.3)`**: nobody wants to wait 30 seconds in a test.

These tests also guard against a new version of LangGraph that behaves differently.
