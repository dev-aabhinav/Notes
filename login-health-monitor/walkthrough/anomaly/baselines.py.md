# `anomaly/baselines.py`

## What this file is for
Answers "what is normal right now?" in two ways. **Hostel:** a new guard remembers only the last two hours. The old warden remembers every Tuesday at 3 a.m.

## The two methods in plain English

**z-score:** how far is a value from normal, measured in "usual steps"?
Example: normally 10 people arrive, give or take 2. Today 20 arrive. Score = (20 − 10) ÷ 2 = 5. Five usual steps away, so very unusual.

**Rolling** uses the last two hours.
- Expected = **mean** (average). Usual step = **standard deviation**, the typical distance from the mean.

**Seasonal** uses the same time in past weeks. *Seasonality* means a pattern that repeats, here every week.
- Expected = **median**, the middle value after sorting.
- Usual step = **MAD** (median absolute deviation): take every value's distance from the median, then the middle one of those.

**Why median and MAD?** Past counts: `2, 3, 2, 500, 3`. The 500 was an old attack.

| | Value | |
|---|---|---|
| Mean | 102 | ruined by one value |
| Median | 3 | not affected |

With a mean, an attack like last week's would look normal today.

## Block by block

**`MAD_TO_STD = 1.4826`**: for bell-shaped data, MAD × 1.4826 equals the standard deviation. This puts both scores on one scale. *If removed:* the seasonal score is about 1.5 times too high.

**`History`** knows two kinds of "nothing".
- A bucket without a row had no events: **zero**.
- A time before the first bucket: **unknown**.
- *If mixed up:* a new installation would think that the past was always 0, and everything is a spike.

**`least_spread`**: the usual step is never less than √expected, and never less than 1.
- Independent arrivals vary by about the square root of their average. With 100 expected, 90 or 110 is nothing special.
- *If removed:* at night all past counts are 0, so the MAD is 0, and we divide by zero.

**`rolling`**: looks at buckets 1 to 24 back, never at the bucket being judged. *If it included it:* an attack would partly excuse itself.

**`seasonal`**
- Up to four weeks back, and 30 minutes either side: 13 buckets per week. One bucket per week would be too few to know what is usual.
- **Fallback:** in the first week, use the previous days at the same time. It then does not know that Sundays are quiet.
- `None` means "no opinion". That is more honest than a guess.
