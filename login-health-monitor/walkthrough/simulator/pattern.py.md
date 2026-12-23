# `simulator/pattern.py`

## What this file is for
Decides how busy it should be at any moment. **Hostel:** knowing that the gate is packed at 9 a.m. and empty at 3 a.m.

## `HOURLY` and `logins_per_minute`
- 24 shares of the busiest hour. They are **invented** to look like an office day. Say so if asked.
- Between hours the value moves in a straight line (**linear interpolation**). At 08:30 it is halfway between 0.55 and 1.00, so 0.775. *Without this*, traffic would nearly double at 09:00 sharp, and our own anomaly detector would flag it.
- `% 24` makes the hour after 23 be 0.
- `weekday() >= 5` is Saturday or Sunday: 40% of the traffic.

With a peak of 40: 09:00 gives 40 logins a minute, 03:00 gives 0.8.

## `poisson`
Real arrivals are random. If you expect 2 people a minute, some minutes bring 0 and some bring 5. The **Poisson distribution** describes independent arrivals like that.

How Knuth's method works: multiply random numbers between 0 and 1 until the product drops below e^(−mean). The number of multiplications before that is the answer.

*If we used the exact average instead:* traffic would be perfectly smooth, false alarms would look impossible, and the M7 results would be too good to be true.

*Limit:* it gets slow for a large mean, and e^(−mean) reaches 0 near 745. We use about 0.7 per second at most.
