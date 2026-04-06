# Solobank Price Monitor

Monitors upstream API pricing and alerts via Telegram if any Solobank gateway endpoint is losing money or has low margin.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## How It Works

1. Fetches current pricing from upstream API providers
2. Compares against Solobank gateway prices
3. Sends Telegram alert if any endpoint margin drops below threshold

## Setup

```bash
cp .env.example .env
```

| Variable | Description |
|----------|-------------|
| `TG_BOT_TOKEN` | Telegram bot token |
| `TG_CHAT_ID` | Telegram chat ID for alerts |

## Run

```bash
npx tsx index.ts
```

## Cron (daily at 9:00 UTC)

```bash
0 9 * * * cd ~/price-monitor && npx tsx index.ts
```

Or use GitHub Actions / systemd timer for production scheduling.

## Related Repos

- [solobank-ai/backend](https://github.com/solobank-ai/backend) -- MPP payment gateway (the service being monitored)
- [solobank-ai/package](https://github.com/solobank-ai/package) -- SDK + MCP + CLI monorepo

## License

MIT
