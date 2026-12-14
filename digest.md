# Daily Tech Digest

Platform: Hermes Agent (Docker, `nousresearch/hermes-agent`)
Model: `nvidia/nemotron-3-ultra-550b-a55b:free` via OpenRouter
Channel: Telegram

## Job settings

| Setting  | Value                              |
|----------|------------------------------------|
| Job ID   | `db4e959b77d5`                     |
| Name     | `tech-digest`                      |
| Schedule | `0 20 * * *` (every day at 20:00)  |
| Timezone | `Europe/Istanbul`                  |
| Delivery | `origin` (the Telegram bot chat)   |

## Interests and sources

- Interests: generative AI for medical imaging, AI agents and open-source LLMs, Python and DevOps tooling
- Sources: Hacker News, GitHub Trending (Python), arXiv (cs.CV, eess.IV, cs.AI), Hugging Face Daily Papers

## Final prompt

```
Build my daily tech digest from the last 24 hours. My interests: (1) generative AI for medical imaging (MRI, GANs, diffusion models), (2) AI agents and open-source LLMs, (3) Python and DevOps tooling (CI/CD, testing, linting). My stack: Python, PyTorch, Django, Docker, GitHub Actions, ruff. Use only these sources: Hacker News front page, GitHub Trending (Python), arXiv new submissions in cs.CV, eess.IV and cs.AI, and Hugging Face Daily Papers. Skip rules: no duplicates (the same story from two sources counts once); no press releases or marketing posts; no generic AI hype or opinion pieces without technical content; no thin listicles; nothing older than 48 hours - use the date shown in search results and drop older items; no vendor product launches for platforms outside my stack (for example a cloud provider's CLI); no items that only loosely fit an interest (for example a math-reasoning LLM is not an agent paper). Budget: at most 8 web searches in total, do not open individual pages just to check dates. If fewer than 5 items qualify, return only those instead of padding. Output 5 to 8 items grouped under category headings matching my interests. For each item give: title, link, one-sentence summary, one sentence on why it matters to me, and the source name as plain text without a link. Reply in English, concise and technical.
```

## What changed after the first run

The first digest included a HashiCorp CI security notice for tools I don't use and loosely related papers (low-light raw image denoising, latent knowledge in foundation models), so I added skip rules for vendor/platform items outside my stack and for loosely matching items (plus a stricter date check and a search budget); in the second run those items were gone.
