---
name: explain-trend
description: Explain what a trend is, where it started, why it is spreading, and who is posting it.
---

# Explain Trend

1. Fetch matching videos and velocity via Deviantly MCP (`check_trend_velocity`, `find_similar_videos`).
2. Identify the earliest high-breakout post, key entities, repeatable format/hook, and platforms involved.
3. Separate facts observed in the dataset from general background context. If data is sparse, state what is missing.
4. Provide: What it is, Origin & timeline, Why it works, Example URLs.

- For free-form text queries or user-uploaded images, describe the subject/scene/text concisely in English and call `search_videos_semantic`.
- Always pass full country names (e.g. `United States`, `Vietnam`, `United Kingdom`).
