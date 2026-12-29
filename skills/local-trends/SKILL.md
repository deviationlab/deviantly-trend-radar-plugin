---
name: local-trends
description: Find rising trends and breakout videos filtered to a specific country such as United States or Vietnam.
---

# Local Trends

1. Use full country names matching `serving.video_radar` (`United States`, `Vietnam`, `United Kingdom`, etc., not ISO-2 codes).
2. Call `get_trend_brief` or `get_local_top_videos` scoped to the requested country.
3. Filter out mislabeled non-local spam scripts when reporting country-specific trends.
4. Present top rising clusters and top breakout videos with links and metrics.

- Always pass full country names (e.g. `United States`, `Vietnam`, `United Kingdom`) — do not pass ISO-2 codes to `serving.video_radar`.
