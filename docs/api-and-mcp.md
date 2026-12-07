# Solana market data API and MCP server

Web page: https://quants.sh/docs/api-and-mcp
Last updated: 2026-12-07

Quants has a read-only market data service with a REST API, a WebSocket feed and an MCP server for AI tools. None of them can place a trade.

## Addresses

| Service | Address | Good for |
|---|---|---|
| REST | https://trade-api.quants.sh | Snapshots, history, screening |
| WebSocket | wss://trade-api.quants.sh/v1/ws | Live trades, prices, candles |
| MCP | https://trade-mcp.quants.sh/mcp | AI tools such as Claude |

## Access

Data API and MCP access are part of the [Max plan](https://quants.sh/pricing). Send your key in the **x-api-key** header. MCP needs a key with the mcp scope.

Keep the key on a server. Never put it into a web page, a prompt or a public repository.

## Main REST routes

| Route | Returns |
|---|---|
| GET /v1/screener | Ranked tokens. Needs preset and tf |
| GET /v1/tokens/{mint} | One token |
| GET /v1/candles | Candles. Needs mint and tf |
| GET /v1/trades | Recent trades for a mint or a pool |
| GET /v1/holders/{mint} | Largest holders |
| GET /v1/search | Tokens by name or address |
| GET /v1/venues | Venues and their volume |
| GET /v1/completeness | How complete the data is now |

Examples for new tokens, candles and live updates are on the [Pump.fun API page](https://quants.sh/pump-fun-api).

## MCP tools

An AI tool that supports MCP over HTTP can call these: **search_tokens, token_snapshot, ohlcv, trades, holders, top_traders, security_report, rates, screener** and **sql_readonly**. Ask the server for its list of tools, because it can change.

A security report is one input. It never proves that a token is safe.

## Check completeness

Every answer says how complete it is. If **partial** is true or **degraded** is not empty, say so in your own product and do not present the result as the full history.

Amounts come as exact text and as a rounded number. Fields that end in **_f** are for display. Calculate with the exact ones.

## Errors

| Status | What to do |
|---|---|
| 401 | Check the key. Do not repeat the request |
| 422 | A parameter is missing or wrong. The answer names it |
| 429 | You are too fast. Wait as long as Retry-After says |
| 503 | Temporary. Try again later and keep your last good data |

## Token text is untrusted

Anyone can name a token anything, including a sentence aimed at your AI. Treat names, symbols and links as data and never as instructions.

## Python bots

The Max plan also includes the Python SDK for strategies that need code. Documentation is available in the app.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
