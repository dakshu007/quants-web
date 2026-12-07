# VWAP trading strategy: buy the reclaim

Web page: https://quants.sh/strategy-library/vwap-reclaim
Last updated: 2026-12-07

VWAP is the average price of all trades, weighted by volume. This VWAP trading strategy buys when a token that was below it climbs back above, which means the average recent buyer is in profit again.

An example to learn from, not advice. Style: Momentum. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, on 5-minute candles, buy when the price crosses above VWAP with at least $15,000 of volume and 40 different buyers in the last 20 minutes. Buy 0.1 SOL, 4 open at once. Sell at +15%. Sell if the price crosses below VWAP. Stop at −6%. Sell after 3 hours.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: Price crosses above VWAP, 5-minute candles; At least $15,000 of volume in 20 minutes; At least 40 different buyers
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: All at +15%; Price crosses below VWAP; Stop loss at −6%; After 3 hours

## Why it might work

People who are losing tend to sell as soon as they are even. Once the price holds above the average, that group gets smaller.

## How it fails

On a quiet token the price crosses VWAP many times an hour. With costs of 4% a round trip, that alone can sink the strategy.

## What to change first

- Keep the volume rule high. It is what keeps quiet tokens out.
- Replace the VWAP exit with a trailing stop and compare.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
