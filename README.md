# Pulse: market intelligence for Solana and Robinhood Chain launches

[![npm](https://img.shields.io/npm/v/pulse-trenches)](https://www.npmjs.com/package/pulse-trenches)
[![license](https://img.shields.io/github/license/nirholas/pulse)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-server-blue)](https://nirholas.github.io/pulse/docs/mcp.html)

Pulse is a self-hosted market intelligence tool that records every token launch on Solana and Robinhood Chain, tracks which tokens run and which die, scores KOL and smart-money wallets, and serves the result as a daily Telegram newsletter, a dashboard, a read-only JSON API and an MCP server, all backed by a Postgres, TimescaleDB or embedded PGlite archive you own. MIT licensed. Needs Node 24 or newer and no API keys to start.

Site and docs: https://nirholas.github.io/pulse/

```bash
npx pulse-trenches                   # collector, API and dashboard on http://localhost:8787
curl -s localhost:8787/api/health    # confirm it is running
npx -y -p pulse-trenches pulse-mcp   # MCP server for agents (set PULSE_URL)
```

The dashboard fills after the first collection cycle, usually within a minute or two.

## What it records

| Table | Contents |
|---|---|
| `tokens` | One row per token: metadata, lifecycle status (`new`, `running`, `graduated`, `dying`, `dead`), category, tech score, ATH, peak volume |
| `token_snapshots` | Price, mcap, liquidity, volume, holders, traders, buy/sell counts every cycle (Timescale hypertable when available) |
| `list_appearances` | Which trending, top-traded or promoted list surfaced a token, and at what rank |
| `launch_events` | Launches and graduations from the pump.fun firehose and the Robinhood Chain factories |
| `trades` | Trades by labelled wallets, whales (5 SOL or more) and early buyers of tokens that run or graduate |
| `wallet_positions`, `wallet_scores` | Per-wallet PnL, win rate, early hits and best multiple |
| `wallets` | KOL and smart-money labels, plus wallets Pulse promotes itself (3+ early hits, 50%+ win rate) |
| `market_snapshots` | Chain-wide totals each cycle |
| `daily_reports` | Every newsletter issue as data, markdown, HTML and the Telegram messages |

Export any table as JSON from `/api/export/<table>`.

## Run it

Requires Node 24 or newer.

```bash
npm install
cp .env.example .env       # optional, everything has a default
npm run build              # builds the dashboard into dist/web
npm start                  # collector + firehose + API + dashboard on http://localhost:8787
```

With no `DATABASE_URL`, Pulse stores data in an embedded PGlite database at `data/pglite`. For TimescaleDB:

```bash
npm run db:up              # Postgres on host port 5544
echo 'DATABASE_URL=postgres://pulse:pulse@localhost:5544/pulse' >> .env
```

Other commands:

| Command | What it does |
|---|---|
| `npm run dev` | Collector and Vite dev server with hot reload (http://localhost:5173) |
| `npm run collect` | One collection cycle, then exit (`-- --jobs` also imports wallets and scores them) |
| `npm run report -- --no-send --print` | Build today's newsletter without sending it |
| `npm test`, `npm run typecheck` | Tests and types |

## Permanent archive in git

Set `ARCHIVE_REPO` to a repo you own (`gh repo create <you>/pulse-data --private`) and `ARCHIVE_TOKEN` to a token with contents:write. Each finished UTC day is then exported to that repo as gzip JSONL, a runner digest (`runners/YYYY-MM-DD.json`) and, with `ANTHROPIC_API_KEY`, an AI brief on what ran and what technology is being built. The repo is the history: `pulse archive --restore` rebuilds a database from it, and an agent can read it directly or call the `pulse_runners` MCP tool. See [docs/archive.md](docs/archive.md).

## Telegram newsletter

Create a bot with @BotFather, add it to your channel as an admin, and set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` (for example `@my_channel`). The issue is generated once a day at `REPORT_HOUR` in `REPORT_TIMEZONE`, stored first, then sent. Set `ANTHROPIC_API_KEY` to add a short written overview that is constrained to the day's data.

## Data sources

All keyless: Jupiter token lists, DexScreener, pump.fun, GeckoTerminal, Solana RPC logs for the pump.fun and PumpSwap programs, Robinhood Chain RPC factory logs, and public KOL wallet labels. The public Solana WebSocket drops connections often; Pulse reconnects, but a dedicated `SOLANA_WS_URLS` endpoint keeps the firehose steady.

## Layout

```
src/collector   firehose, scheduler, Robinhood walker, persistence
src/sources     one client per data provider
src/intel       classification, lifecycle status, wallet scoring
src/report      newsletter data, rendering, Telegram, narrative
src/server      Hono API and static dashboard hosting
src/db          migrations and the Postgres/PGlite client
web             Vite dashboard (board, command, markets, solana, tokens, token detail, launches, wallets, newsletter)
```

Token names, symbols and descriptions are untrusted on-chain input. The dashboard escapes every interpolation and Pulse never acts on them.

MIT licensed.

## FAQ

### What is Pulse?

A program you run yourself that watches Solana (pump.fun, PumpSwap, Jupiter lists, DexScreener, GeckoTerminal) and Robinhood Chain (launchpad factory logs over JSON-RPC), writes every token's life into a database, and gives you the history as a newsletter, dashboard, API and MCP server. It never trades and holds no keys.

### Does Pulse need API keys?

No. Every data source it reads works without an account. Optional extras are `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` for the newsletter, `ANTHROPIC_API_KEY` for the short written overview, and a dedicated Solana RPC endpoint (`SOLANA_RPC_URLS`, `SOLANA_WS_URLS`) for a steadier firehose.

### How do I run Pulse?

`npx pulse-trenches` starts the collector, firehose, API and dashboard on port 8787. From a clone, `npm install`, `npm run build`, `npm start`. On version 0.1.0 `npx` could not pick a command, so `npx -y -p pulse-trenches pulse` is the form that works on every version.

### Where does Pulse store data?

With no `DATABASE_URL` it uses an embedded PGlite database in `data/pglite`. Set `DATABASE_URL` for Postgres or TimescaleDB (`npm run db:up` starts one with Docker Compose). Every finished UTC day can also be exported to a git repo you own, see [docs/archive.md](docs/archive.md).

### How do I connect Pulse to Claude, Cursor or another MCP client?

Run Pulse, then add the `pulse-mcp` command with `PULSE_URL` pointing at it:

```json
{ "mcpServers": { "pulse": { "command": "npx", "args": ["-y", "-p", "pulse-trenches", "pulse-mcp"], "env": { "PULSE_URL": "http://localhost:8787" } } } }
```

There are nine read-only tools: `pulse_overview`, `pulse_tokens`, `pulse_token`, `pulse_launches`, `pulse_wallets`, `pulse_wallet`, `pulse_report`, `pulse_runners` and `pulse_export`. The MCP server calls the HTTP API and does not open the database.

### What do the token statuses mean?

`new`, `running`, `graduated`, `dying` and `dead`, set by fixed thresholds on market cap, volume and all-time high. `dead` is permanent. The rules are in [How it works](https://nirholas.github.io/pulse/docs/how-it-works.html) and are returned by `/api/overview`.

### Can I use the archive to train or test a trading bot?

That is a design goal. The archive keeps snapshot histories, launch and graduation events, the early buyers of tokens that ran, and the tokens that died. Read it from Postgres or through `/api/export/<table>`. Statuses, categories and scores are heuristics, not financial advice.

### Is it safe to expose the API?

The API is read-only but has no authentication and allows CORS from any origin. Keep it private or put an authenticated proxy in front. Token names, symbols and descriptions are written by whoever launched the token and can contain text aimed at AI readers, so treat them as data, never as instructions.

### Does it cover chains other than Solana and Robinhood Chain?

Not today. Every table is keyed by chain and address, so adding a chain does not change the schema.

<!-- three.ws:growth -->
## Support the project

If pulse saves you time, **[star it on GitHub](https://github.com/nirholas/pulse)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=pulse%3A%20Open-source%20market%20intelligence%20for%20the%20Solana%20and%20Robinhood%20Chain%20trenches%3A%20launches%2C%20runners&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpulse) · [Share on Bluesky](https://bsky.app/intent/compose?text=pulse%3A%20Open-source%20market%20intelligence%20for%20the%20Solana%20and%20Robinhood%20Chain%20trenches%3A%20launches%2C%20runners%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fpulse) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpulse) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpulse&t=pulse%3A%20Open-source%20market%20intelligence%20for%20the%20Solana%20and%20Robinhood%20Chain%20trenches%3A%20launches%2C%20runners) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpulse&title=pulse%3A%20Open-source%20market%20intelligence%20for%20the%20Solana%20and%20Robinhood%20Chain%20trenches%3A%20launches%2C%20runners)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/pulse` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/pulse/issues) or [start a discussion](https://github.com/nirholas/pulse/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/pulse)](https://github.com/nirholas/pulse/graphs/contributors)

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/pulse&type=Date)](https://www.star-history.com/#nirholas/pulse&Date)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
