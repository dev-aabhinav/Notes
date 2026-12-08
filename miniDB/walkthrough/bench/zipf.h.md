# Walkthrough: `bench/zipf.h`

A **Zipfian** random generator: rank 0 is the most popular, and P(rank i) is proportional to
`1 / (i+1)^theta`. Real workloads look like this (a few hot products, users, pages; a long tail).
`theta = 0.99` is the YCSB default.

**Analogy.** In a library, a handful of books are borrowed all the time and most are borrowed almost
never. Zipf is the formula for "how much more popular is the 1st book than the 100th".

## Algorithm
Gray et al., "Quickly Generating Billion-Record Synthetic Databases" (SIGMOD 1994), the one YCSB's
`ZipfianGenerator` uses:
- Setup computes `zeta(n, theta) = sum over i=1..n of 1/i^theta` once: **O(n)** (for 10M keys, a
  noticeable one-off cost, which is why `hash_growth` only builds it for Zipf streams).
- Each sample is **O(1)**: draw `u` uniform in [0,1); the first two ranks are handled exactly, the rest
  by a closed-form approximation `n * (eta*u - eta + 1)^alpha`.
- Valid for `theta > 0, theta != 1` (`alpha = 1/(1-theta)` divides by zero at 1). The code uses 0.99
  and 1.2.

`TopProbability() = 1 / zeta_n` is the theoretical share of rank 0; `hash_growth` prints measured vs
theory as a sanity check of the generator.

`std::mt19937_64 rng_` (Mersenne Twister) seeded explicitly: reproducible streams.
