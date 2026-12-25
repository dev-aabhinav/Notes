# `bench/report.py`, `copies.sh` and `copies.yml`

## `report.py`
Turns the saved runs into tables. No numbers are typed by hand into the documents.

- **`middle_and_worst`**: a missed fault becomes `inf` (infinitely slow) before sorting. *If we left misses out:* a rule that catches 1 of 8 faults in 10 seconds would look better than one that catches all 8 in 60.
- **Median, not mean:** one slow run would pull a mean up. The worst value is shown separately, so nothing is hidden.
- **The medians of the four steps need not add up** to the median of the whole. The middle run of one step can be a different run than the middle of another.

## `copies.sh` and `copies.yml`
Start several complete stacks side by side. Most of a measurement is waiting for calm, and waiting needs no processor.

- **`COMPOSE_PROJECT_NAME`** gives each copy its own containers, network and data.
- **`!override` and `!reset`** replace or remove the ports of the main file. Otherwise Compose would *add* to the list and the copies would fight over port 9090.
- **`COPY`** is the digit in front of the port: copy 2 has Prometheus on 29090.
- **`source ... use 2`**: `source` runs the script in the current shell, so the variables stay. A normal start would set them in a child that ends at once.

**The danger:** if the machine is too busy, we measure our own load. So each run saves the load.
