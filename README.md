# Deviantly – Trend Radar for Claude

**Spot rising short-form trends and breaking topics before everyone else.**

Deviantly Trend Radar brings live multi-creator trend clusters, local viral feeds, 60-day trend velocity curves, and semantic video search into Claude across TikTok, YouTube Shorts, and Instagram Reels.

[Website](https://deviantly.ai) · [Open the app](https://app.deviantly.ai) · [Plans](https://deviantly.ai/pricing) · [Docs](https://mcp.deviantly.ai/docs) · [Support](https://deviantly.ai/claude/support) · [Privacy](https://deviantly.ai/privacy)

## What you can do

| Skill | Use it to | Try asking |
| --- | --- | --- |
| `trend-brief` | Summarize top multi-creator trends and breaking topics today or this week | *"Summarize the biggest short-form trends in the United States over the last 7 days."* |
| `explain-trend` | Explain what a trend is, where it started, and which videos are driving it | *"Explain why this trend is blowing up and show representative videos."* |
| `trend-or-fad` | Track daily video count, creators, views, and lifecycle stage over up to 60 days | *"Is 'matcha' a lasting trend or a short-lived fad in the United States over the last 30 days?"* |
| `local-trends` | Filter top viral short-form videos by country and platform | *"Show the top trending TikTok videos in Vietnam over the last 72 hours."* |
| `watch-topic` | Check whether a topic is currently spiking vs its 7-day baseline | *"Check if this topic is spiking today compared to the last 7 days."* |

### Example prompts

- Summarize the biggest short-form trends in the United States over the last 7 days.
- Show the top trending TikTok videos in Vietnam over the last 72 hours.
- Is "matcha" a lasting trend or a fading fad over the last 30 days?
- Explain why this topic is trending and find similar videos driving it.
- Find short-form videos matching this product photo or visual description.

## Who it is for

Everyday trend watchers, marketers, social media teams, journalists, researchers, and brand teams tracking what is taking off across short-form video.

## How to use

1. Enable **Deviantly – Trend Radar** in Claude's Plugins or Connectors view (or install in Claude Code with `/plugin install deviantly-trend-radar --marketplace deviationlab/deviantly-trend-radar-plugin`) and sign in with your Deviantly account via OAuth.
2. Free accounts include 5 data lookups per day, resetting at 00:00 UTC; see [Plans](https://deviantly.ai/pricing) for higher limits.
3. Ask about any country, topic, or visual concept in plain language.

## Good to know

- Country filters use full English country names (such as `United States`, `Vietnam`, or `United Kingdom`) rather than ISO-2 codes.
- Trend clusters and local feeds focus on the last 1–7 days; use velocity checks for up to 60 days of history.
- View counts and lifecycle stages reflect observed short-form activity and do not guarantee future performance.

## Data and privacy

- **Zero local code execution**: This plugin contains only Markdown skills and JSON configuration—no binaries, scripts, or hardcoded API keys.
- **Hosted service**: The plugin connects to `https://mcp.deviantly.ai/mcp/trend-radar` via OAuth. It reads public short-form video trend data available to your Deviantly account and sends your queries to that service.
- **Read-only research**: All trend tools are read-only; the only write action is an optional user-initiated feedback report. The plugin stores nothing locally and does not access your local files, email, or other accounts.
- [Privacy Policy](https://deviantly.ai/privacy) · [Support](https://deviantly.ai/claude/support)

## License

MIT License — see [LICENSE](LICENSE).
