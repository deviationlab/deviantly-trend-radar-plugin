---
name: watch-topic
description: Check a specific topic for recent spikes and define alert thresholds for ongoing monitoring.
---

# Watch Topic

1. Call `check_trend_velocity` and `get_local_top_videos` with the target keyword.
2. Compare the most recent 24h against the 7-day daily average (videos, unique creators, views, `breakout_score`).
3. Report whether the topic is currently spiking and propose concrete alert thresholds for scheduled checks.

- Always pass full country names (e.g. `United States`, `Vietnam`, `United Kingdom`).
