# `simulator/people.py`

The list of fifty synthetic people.

- **`@dataclass(frozen=True)`**: a small class with fixed fields. `frozen` means it cannot be changed after creation. Nobody can alter a person halfway through a run by accident.
- **`random.Random(seed)`**: our own random generator with a fixed start. The same seed always gives the same people. *If we used `random.choice` directly,* any other code using `random` would change the result.
- **`# noqa: S311`**: tells the linter this random number is not for security. For passwords we use `secrets` instead.
- **`203.0.113.x`**: addresses reserved for documentation. They belong to nobody, so no real person's address appears in the project.
- **`typo_rate`**: some people never mistype, some do it in 1 of 10 visits. That gives a natural background of failed logins, so "any failed login" is not enough to spot an attack.
