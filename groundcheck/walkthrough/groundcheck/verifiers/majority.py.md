# `groundcheck/verifiers/majority.py`: the "always supported" baseline

**Analogy:** a checker who stamps "backed up" on every statement without reading anything.

**What it does:** returns `supported` with confidence 1.0 for every claim.

**Why it exists:** to make the base-rate problem visible *with a measured number* instead of an argument. On RAGTruth test it gets **0.914 accuracy** while its flag recall is **0.000** (it catches no problems), and its ECE (0.086) is even lower than word overlap's (0.111). Those two facts are why accuracy and ECE are never headline metrics on their own (ADR 0022).

**Confidence 1.0:** it is always certain; calibration metrics then simply measure how often "supported" is right (ECE = 1 − accuracy).
