# Ichimoku cloud strategy for crypto breakouts

Web page: https://quants.sh/strategy-library/ichimoku-cloud-breakout
Last updated: 2026-12-07

The Ichimoku cloud draws a zone where past prices were in balance. This Ichimoku cloud strategy buys when the price rises above that zone and the fast line is above the slow line.

An example to learn from, not advice. Style: Trend following. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, on 1-hour candles, buy when the price crosses above Ichimoku senkou span A, is above senkou span B, and tenkan-sen is above kijun-sen. Buy 0.1 SOL, 3 open at once. Sell when the price crosses below kijun-sen. Stop at −12%. Sell after 5 days.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: Price crosses above senkou span A, 1-hour candles; Price is above senkou span B; Tenkan-sen is above kijun-sen
- Size: 0.1 SOL a trade, 3 open at once
- Sell at whichever comes first: Price crosses below kijun-sen; Stop loss at −12%; After 5 days

## Why it might work

Three conditions have to agree: position, trend and momentum. That removes many of the weak breakouts that a single line would accept.

## How it fails

It needs a long history and gives few signals. If price falls straight back into the cloud, you lose on a trade that looked perfect.

## What to change first

- Use 4-hour candles for older tokens.
- Swap the kijun exit for a trailing stop and compare.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
