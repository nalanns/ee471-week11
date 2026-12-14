# Daily Briefing Bot

Platform: Hermes Agent (Docker, `nousresearch/hermes-agent`)
Model: `nvidia/nemotron-3-ultra-550b-a55b:free` via OpenRouter
Channel: Telegram (allow-list: `TELEGRAM_ALLOWED_USERS`)

## Job settings

| Setting  | Value                                  |
|----------|----------------------------------------|
| Job ID   | `767924887ca3`                         |
| Name     | `daily-briefing`                       |
| Schedule | `0 8 * * 1-5` (weekdays at 08:00)      |
| Timezone | `Europe/Istanbul`                      |
| Delivery | `origin` (the Telegram bot chat)       |
| Repeat   | ∞                                      |

## Prompt

```
Search the web for news from the last 24 hours about AI agents and open-source LLMs. Pick the 3 most important stories and skip duplicates and press-release fluff. Link to the original source (official blog, arXiv, GitHub, or the outlet that broke the story), not aggregator sites. Reply in English. Start with the line 'AI Briefing - <today's date>'. For each story give: a bold headline, a 2-sentence summary, one sentence on why it matters, and the source link. Tone: concise and neutral. Keep it under 250 words.
```

## Prompt iteration

The first manual test linked to news aggregator sites instead of the original sources, so a rule requiring original-source links was added.

## Commands

```bash
docker exec -it hermes hermes cron list
docker exec -it hermes hermes cron run 767924887ca3
```
