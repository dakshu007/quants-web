# SuperTrend strategy with a trailing stop

Web page: https://quants.sh/strategy-library/supertrend-trailing-stop
Last updated: 2026-12-07

This SuperTrend strategy buys when the price closes above the SuperTrend line and sells when it falls back below. A trailing stop protects a fast gain that the slower line would give back.

An example to learn from, not advice. Style: Momentum. Plans: Pro or Max.

## Prompt

> Among the 50 most traded tokens, buy when the price crosses above SuperTrend (10, 3) on 15-minute candles, with at least 100 swaps in the last 30 minutes. Buy 0.1 SOL, 3 open at once. Sell when the price crosses below SuperTrend. Trail 12% below the top once it is up 15%. Stop at −10%. Sell after 2 days.

## Rules

- Tokens: The 50 most traded tokens
- Buy when all are true: Price crosses above SuperTrend (10, 3), 15-minute candles; At least 100 swaps in 30 minutes
- Size: 0.1 SOL a trade, 3 open at once
- Sell at whichever comes first: Price crosses below SuperTrend; Trailing stop of 12%, active from +15%; Stop loss at −10%; After 48 hours

## Why it might work

SuperTrend moves with volatility. It stays further away in wild markets and closer in calm ones, so normal noise shakes you out less often.

## How it fails

In a sideways market it flips again and again, and each flip costs you two sets of fees.

## What to change first

- Change the multiplier from 3 to 2 for earlier signals, or to 4 for fewer.
- Try the 1-hour chart before you change anything else.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
