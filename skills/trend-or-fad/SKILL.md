---
name: trend-or-fad
description: Evaluate whether a topic is emerging, peaking, cooling down, or a short-lived fad using velocity curves.
---

# Trend or Fad

1. Call `check_trend_velocity` for the keyword/topic across 7–14 days (or compare daily video count, unique creators, views, and `breakout_score`).
2. Inspect `Emerging` / `Rising` / `Saturated` counts and day-over-day growth.
3. Return a clear verdict: `Emerging`, `Accelerating`, `Peaking`, `Cooling / Post-peak`, or `Short-lived Fad`, backed by exact daily numbers.

- Always pass full country names (e.g. `United States`, `Vietnam`, `United Kingdom`).
