# EMA crossover strategy with the 9 and 21 EMA

Web page: https://quants.sh/strategy-library/ema-crossover
Last updated: 2026-12-07

The EMA crossover strategy is the best-known trend rule. Buy when the 9-period average crosses above the 21-period one, and sell when it crosses back. It is easy to understand and easy to test, and it is a useful benchmark for everything else.

An example to learn from, not advice. Style: Trend following. Plans: Pro or Max.

## Prompt

> Among the 50 most traded tokens, on 15-minute candles, buy when the 9 EMA crosses above the 21 EMA. Buy 0.1 SOL, 4 open at once. Sell when the 9 EMA crosses below the 21 EMA. Stop at −10%. Sell after 2 days.

## Rules

- Tokens: The 50 most traded tokens
- Buy when all are true: 9 EMA crosses above the 21 EMA, 15-minute candles
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: 9 EMA crosses below the 21 EMA; Stop loss at −10%; After 48 hours

## Why it might work

It can never miss a large trend, because a large trend must push the fast average above the slow one.

## How it fails

It also buys every fake start. In sideways markets the crosses come quickly, and each round trip pays fees twice.

## What to change first

- Move to 1-hour candles before you change the lengths.
- Add ADX above 20 to skip sideways markets.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
