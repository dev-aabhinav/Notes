# `tests/test_evaluation.py`

A mistake in the exam looks like a good student. So the exam has its own tests.

- **`FakeLLM`** gives two causes. The first is bad and its claim does not hold. With the claim check, the good one moves to first place. So the test can see that "with" and "without" are really different.
- **`test_unknown_is_neither_right_nor_wrong`**: five invented answers, counted by hand.
- **`test_the_mock_is_never_graded`** keeps us honest.
- **`test_spending_stops_before_the_limit`**: up to 100 calls with a limit of two cents.
- **`test_the_stopwatch_does_not_give_the_answer_away`** reads everything that was printed before the answer and looks for the name and the cause of *any* fault.
- **The first test** puts one second between the alert and the first entry. My first version did not, and a clock that started too late passed it.
