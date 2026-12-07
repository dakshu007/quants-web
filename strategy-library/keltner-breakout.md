# Keltner channel strategy for volatility breakouts

Web page: https://quants.sh/strategy-library/keltner-breakout
Last updated: 2026-12-07

Ten percent is nothing for one token and a huge move for another. This Keltner channel strategy adjusts to that. It buys when the price closes above a band whose width follows the token's own recent range.

An example to learn from, not advice. Style: Momentum. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, on 15-minute candles, buy when the price crosses above the upper Keltner channel (20, 2) and volume in the last 30 minutes is above $25,000. Buy 0.1 SOL, 4 open at once. Sell half at +20%. Sell the rest when the price crosses below the middle line. Stop at −9%. Sell after one day.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: Price crosses above the upper Keltner channel (20, 2), 15-minute candles; At least $25,000 of volume in 30 minutes
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: Half at +20%; Price crosses below the middle line; Stop loss at −9%; After 24 hours

## Why it might work

The band is built from average true range, so the same rule fits calm and wild tokens without changing the numbers.

## How it fails

A single large candle can poke through the band and close the move in one go. You then hold the top.

## What to change first

- Widen the band to 2.5 if you catch too many one-candle spikes.
- Compare it with the Bollinger version of the same idea.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
