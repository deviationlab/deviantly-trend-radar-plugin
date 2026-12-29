---
name: trend-brief
description: Summarize the top rising trends across TikTok, YouTube Shorts, and Instagram Reels for today or the past 7 days.
---

# Trend Brief

1. Use the Deviantly MCP connector (`get_trend_brief` when available; otherwise query `serving.video_radar` / `video_radar` clusters).
2. Name each cluster clearly from its member video titles/captions, assign `trend_type` (`news_drama` | `challenge_format` | `story_format` | `product_haul` | `meme_format` | `fandom_edit`).
3. Drop generic reaction clusters (e.g. "It's a joke", "He loves it") and spam clones (`avg_sim >= 0.94`, fewer than 4 unique creators).
4. For `breaking_news` / unverified rumors, explicitly label them as unverified circulating reports.
5. Output a concise table: Rank, Trend Name, Type, Videos/Creators, Views, Breakout Score, 1-line summary, Representative URL.

- For a single round-trip overview (clusters + local top videos + optional keyword velocity), call `get_trend_radar_snapshot`.
- Always pass full country names (e.g. `United States`, `Vietnam`, `United Kingdom`).
