# The Eight O'Clock

A short daily news briefing, published each morning at 8:00 (Amsterdam time).

- `index.html` is the site.
- `editions/YYYY-MM-DD.json` holds one edition per day; `editions/index.json` lists them, newest first.
- The "Earlier editions" buttons show only the last 7 days (Amsterdam time), worked out by the page itself, so nothing needs cleaning up. Older editions stay in `editions/` and remain searchable.
- Sources: BBC, The Economist, NRC, de Volkskrant, Reuters, Financial Times, The New York Times.

## Ask about the news

`worker/` is a small Cloudflare Worker that answers questions using only the archived editions, with links to the original articles. It uses Claude Haiku 5.5 and stops answering once the month's spending reaches US$2.00 (set in `worker/wrangler.toml`). Each visitor can ask 5 questions a day. The workflow in `.github/workflows/deploy-ask.yml` deploys it when the repository secrets `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` and `ANTHROPIC_API_KEY` are set, and writes the service address to `ask.json`. The question box appears on the site only when the service is running and under its limit.
