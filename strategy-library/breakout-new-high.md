# Breakout trading strategy on 15-minute candles

Web page: https://quants.sh/strategy-library/breakout-new-high
Last updated: 2026-12-07

A breakout trading strategy buys when a token trades above a level it could not pass before. Here that level is the upper Donchian channel, the highest price of the last 96 candles, which is one day on a 15-minute chart.

An example to learn from, not advice. Style: Momentum. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, buy when the price crosses above the upper Donchian channel of 96 periods on 15-minute candles, with at least $20,000 of volume in the last 30 minutes. Buy 0.1 SOL, 4 open at once. Sell half at +20%, trail the rest 10% below the top. Stop at −8%. Sell after 24 hours.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: Price crosses above the 96-period Donchian high, 15-minute candles; At least $20,000 of volume in 30 minutes
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: Half at +20%; Trailing stop of 10%; Stop loss at −8%; After 24 hours

## Why it might work

At a new high nobody is waiting to sell at break-even. Moves can run further than they look like they should.

## How it fails

Most breakouts fail. The strategy loses often, in small amounts, and depends on a few large winners. Cut those short and nothing is left.

## What to change first

- Test 48, 96 and 192 candles.
- Do not tighten the trailing stop until you have checked what it does to the best trades.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
