# Parabolic SAR strategy with an SMA filter

Web page: https://quants.sh/strategy-library/parabolic-sar-trend
Last updated: 2026-12-07

Parabolic SAR places a dot under the price that moves up faster as a trend goes on. This Parabolic SAR strategy uses the dots to leave and a moving average to decide whether to enter at all.

An example to learn from, not advice. Style: Trend following. Plans: Pro or Max.

## Prompt

> Among the 50 most traded tokens, on 15-minute candles, buy when the price crosses above Parabolic SAR and is above the 100 SMA. Buy 0.1 SOL, 4 open at once. Sell when the price crosses below Parabolic SAR. Stop at −9%. Sell after one day.

## Rules

- Tokens: The 50 most traded tokens
- Buy when all are true: Price crosses above Parabolic SAR, 15-minute candles; Price is above the 100 SMA
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: Price crosses below Parabolic SAR; Stop loss at −9%; After 24 hours

## Why it might work

SAR tightens by itself. Early in a trend it gives the price room, and later it stays close and protects the gain.

## How it fails

It always has an opinion. Without the moving average filter, it would buy half of all sideways noise.

## What to change first

- Lower the acceleration step from 0.02 to 0.01 for more room.
- Test the same rules on 1-hour candles.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
