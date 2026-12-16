# AGENTS.md

Briefing for AI coding agents working in this repo. Humans: see [README.md](README.md).

## What this is

A reference app and starter kit for the **Vybe Solana API**. Enter a Solana token mint (SPL or Token-2022) and it shows token stats and metadata, the last 1000 trades summarized by program, market and quote token, the top 100 traders by 30-day realized PnL, and the top 100 holders.

- Live demo: https://solana-token-metadata-api.vybenetwork.com/
- Backend: Node.js + Express (TypeScript, run with `tsx`). It proxies the Vybe API so the API key never reaches the browser.
- Frontend: plain HTML/CSS in `public/` plus TypeScript in `src/frontend/app.ts`, compiled to `public/app.js`.

## Setup and commands

- Node version is in `.nvmrc` (22). Engines require Node >= 20.
- `npm install`
- `cp .env.example .env`, then set `VYBE_API_KEY`
- `npm start`: builds the frontend (`prestart`) and serves http://localhost:3000
- `npm run dev`: start the server without rebuilding the frontend
- `npm run build:frontend`: compile `src/frontend/app.ts` to `public/app.js`
- `npm run typecheck`: run this after every change. There is no test suite, so typecheck plus a manual load of the BONK mint in the browser is the check.

## Vybe API essentials

- Base URL: `https://api.vybenetwork.xyz`
- Auth header: `X-API-KEY: <key>` (plus `Accept: application/json`)
- Get a key: https://vybe.fyi/api-pricing (free plan available; paid plans raise the rate limit)
- Example mint (BONK): `DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263`
- Numeric fields such as `priceUsd`, `marketCapUsd`, `volume24hUsd` can arrive as strings. Parse before doing math.

Endpoints this app calls:

| Vybe endpoint | Local proxy | Source file | Docs |
|---|---|---|---|
| `GET /v4/tokens/{mintAddress}` | `GET /api/tokens/:mint` | `src/api/tokens.ts` | https://docs.vybenetwork.com/reference/get_token_details_v4.md |
| `GET /v4/tokens/{mintAddress}/top-holders` | `GET /api/tokens/:mint/top-holders` | `src/api/holders.ts` | https://docs.vybenetwork.com/reference/get_top_holders_v4.md |
| `GET /v4/trades` | `GET /api/trades` | `src/api/trades.ts` | https://docs.vybenetwork.com/reference/get_trade_data_program_v4.md |
| `GET /v4/programs/labeled-program-accounts` | `GET /api/programs/labeled-program-account` (single), `POST /api/programs/labeled-program-accounts` (batch) | `src/api/trades.ts` | https://docs.vybenetwork.com/reference/get_known_program_accounts_v4.md |
| `GET /v4/wallets/top-traders` | `GET /api/wallets/top-traders` | `src/api/trades.ts` | https://docs.vybenetwork.com/reference/get_top_traders_v4.md |
| Metaplex metadata (not Vybe) | `GET /api/token-symbol/:mint`, `POST /api/token-symbols` (batch) | `src/api/token-symbol.ts` | n/a |

For any other Vybe endpoint, use the Vybe MCP server (below) or the Markdown docs at https://docs.vybenetwork.com (append `.md` to a reference URL).

## Vybe MCP server

This repo ships MCP configs (`.mcp.json` for Claude Code, `.cursor/mcp.json` for Cursor) pointing at the hosted **Solana MCP by Vybe**: `https://mcp.vybenetwork.xyz`. Use it to look up endpoint schemas and make live Vybe calls instead of guessing request or response shapes. Setup guide: https://docs.vybenetwork.com/docs/mcp

## Code map

- `src/server.ts`: Express entry point, Vybe proxy routes, serves `public/`
- `src/config.ts`: env loading, API base URL, timeouts (60s per Vybe request)
- `src/api/client.ts`: Axios wrapper with retries (up to 5, 2s apart) and readable errors
- `src/api/index.ts`: `createClient(apiKey)` wires every API method
- `src/types/api.ts`: interfaces matching Vybe response shapes
- `src/frontend/app.ts`: all UI logic, compiled to `public/app.js`
- `public/`: `index.html`, `app.css`, SEO and agent files (`llms.txt`, `llms-full.txt`, `robots.txt`, `sitemap.xml`), `bonk-snapshot.json` preload

## How to add a new Vybe endpoint

1. Add the response interface to `src/types/api.ts`.
2. Add a method in the matching `src/api/*.ts` file using the shared client from `src/api/client.ts` (do not create a new Axios instance).
3. Wire it in `src/api/index.ts`.
4. Add a proxy route in `src/server.ts` under `/api/...`. The browser must only call local `/api/*` routes, never `api.vybenetwork.xyz` directly.
5. Render it in `src/frontend/app.ts` with its own section loading state and a `Failed (code X)` state, so one failing section never blocks the others.
6. Document the endpoint in `README.md` (endpoints section) and in `public/llms.txt` and `public/llms-full.txt`.
7. Run `npm run typecheck` and load the BONK mint in the browser.

## Rules

- Never commit `.env` or any API key. Never hardcode a key, and never send it to the frontend.
- `public/app.js` is generated and gitignored. Edit `src/frontend/app.ts` instead.
- Dependencies are pinned to exact versions (no `^` or `~`). Keep it that way.
- Keep TypeScript strict. Do not add `any` to silence errors.
- Respect rate limits: keep the staged request order (2s between stages) and the concurrency limit of 2 on program-label lookups.
- When you change what the page shows, update `public/llms.txt`, `public/llms-full.txt` and the `<lastmod>` date in `public/sitemap.xml`.
- `scripts/` and `data/` are gitignored on purpose (private deploy script, runtime caches). Do not add files there expecting them to be committed.

## Troubleshooting

- 403: wrong key, a key without access to that endpoint, or an IP-restricted key on a server.
- Timeouts: the API may be under load. The client already retries. Do not raise the 60s timeout to hide it.
