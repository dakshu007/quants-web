# Pump.fun API for new tokens, candles and trades

Web page: https://quants.sh/pump-fun-api
Last updated: 2026-12-07

Pump.fun tokens trade through public Solana programs, so their data can be read by anyone with the right tools. The Quants market data API does that work for you and returns plain JSON. It is read-only.

## What you can get

| Data | Route |
|---|---|
| New Pump.fun launches | /v1/screener with preset=new |
| Most traded tokens | /v1/screener with preset=volume |
| OHLCV candles, 1 second to 1 day | /v1/candles |
| Recent buys and sells | /v1/trades |
| Largest holders | /v1/holders/{mint} |
| One token's snapshot | /v1/tokens/{mint} |

## Newest Pump.fun tokens

```bash
curl "https://trade-api.quants.sh/v1/screener?preset=new&tf=1h&venue=pump.fun&limit=20" \
  -H "x-api-key: $QUANTS_API_KEY"
```

Each row has the **mint**, the price in dollars (**price_f**), 24-hour volume (**vol24_usd_f**), the number of trades (**txns24**), the share of buys (**buy_share_f**) and the age in days (**age_days_f**).

Names are often empty in the first seconds. Show the address until they arrive.

## Candles for one token

```bash
curl "https://trade-api.quants.sh/v1/candles?mint=TOKEN_ADDRESS&tf=5m&limit=500" \
  -H "x-api-key: $QUANTS_API_KEY"
```

| Field | Meaning |
|---|---|
| ts | Start of the candle, in milliseconds |
| o_f, h_f, l_f, c_f | Open, high, low, close in dollars |
| v_usd_f | Volume in dollars |
| n | Number of trades |

Candles without trades are left out, so check the time between two rows. A single odd swap can create an extreme high or low. Our own [backtester](https://quants.sh/tools/backtest) trims those, and yours should too.

## In JavaScript

```js
const res = await fetch(
  "https://trade-api.quants.sh/v1/screener?preset=new&tf=1h&venue=pump.fun&limit=20",
  { headers: { "x-api-key": process.env.QUANTS_API_KEY } },
);
if (res.status === 429) throw new Error("Slow down and retry later");
const { data, completeness } = await res.json();
if (completeness.partial) console.warn("Partial data", completeness.degraded);
console.log(data.map((t) => [t.mint, t.price_f, t.txns24]));
```

Call it from a server. The API does not send the headers that a browser needs to call it from another site, and a key in a web page is public.

## Live updates

Connect to **wss://trade-api.quants.sh/v1/ws**, wait for the hello message, then subscribe:

```json
{ "op": "sub", "topics": [{ "t": "md.sol.candle.TOKEN_ADDRESS.1m" }] }
```

You get one snapshot and then changes with a sequence number. If a number is missing, drop your copy and subscribe again.

## Use it from an AI tool

The same data is available as an MCP server at **https://trade-mcp.quants.sh/mcp** for Claude and other tools that support MCP over HTTP. It needs a key with the mcp scope. [See the list of tools](https://quants.sh/docs/api-and-mcp).

## Is there an official Pump.fun API?

Pump.fun publishes [documentation of its fees and its bonding curve](https://pump.fun/docs/fees), and its programs are public on Solana. This page is about the Quants API. Quants is not connected with Pump.fun.

## Limits to know

- **Read-only.** It cannot create tokens or place trades.
- **Coverage is growing.** Each answer tells you if it is partial. Do not treat it as the complete history.
- **Liquidity and market value** are often missing for very young tokens.
- **Access** is part of the [Max plan](https://quants.sh/pricing). Contact us if you need higher limits.

## Questions

### Is the Pump.fun API free?

Data API and MCP access are part of the Quants Max plan at $99 a month. The live token list and the backtester on this site use the same data and are free to use.

### Can I create or trade tokens with this API?

No. It only reads market data. To trade by rules, use a Quants strategy. To create tokens, use Pump.fun itself.

### How fast is new token data?

New tokens usually appear within seconds of their first trades. For changes as they happen, use the WebSocket feed.

### Does it cover PumpSwap?

Yes. It covers PumpSwap, Meteora and Meteora DBC as well. Ask /v1/venues for the current list.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
