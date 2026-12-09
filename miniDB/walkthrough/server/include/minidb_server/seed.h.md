# Walkthrough: `server/include/minidb_server/seed.h` (M7)

**Library analogy.** On opening day the library stocks its public shelves from the same catalogue every
time, so a guidebook written today ("ask for the users in Pune aged 30") gives the same answer in every
branch, forever.

- Three shared tables (line 5): `users` 10,000 rows, `orders` 50,000, `products` 200, with six indexes chosen
  so the planner has interesting choices: a composite `(city, age)` index, a selective `orders_user`,
  an unselective `orders_status` (5 values: the planner should often prefer a scan).
- **Deterministic**: a fixed random seed, so every deployment holds the same data.
- `SeedSharedData` returns whether it created the tables. Tests call it with smaller sizes (300 / 1,000).
