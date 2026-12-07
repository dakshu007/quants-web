# Bollinger Bands strategy: buy the bounce

Web page: https://quants.sh/strategy-library/bollinger-band-bounce
Last updated: 2026-12-07

Bollinger Bands show how far a price is from its average compared with its usual swings. This Bollinger Bands strategy buys when the price returns inside the lower band, and aims for the average in the middle.

An example to learn from, not advice. Style: Dip buying. Plans: Pro or Max.

## Prompt

> Among the 50 most traded tokens, on 15-minute candles, buy when the price crosses back above the lower Bollinger Band (20, 2). Only tokens with at least $50,000 of liquidity. Buy 0.1 SOL, 4 open at once. Sell when the price crosses above the middle band. Stop at −8%. Sell after 12 hours.

## Rules

- Tokens: The 50 most traded tokens with at least $50,000 of liquidity
- Buy when all are true: Price crosses above the lower Bollinger Band (20, 2), 15-minute candles
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: Price crosses above the middle band; Stop loss at −8%; After 12 hours

## Why it might work

When nothing important has changed, prices tend to move back towards their average. The strategy collects many small gains in calm markets.

## How it fails

When something has changed, the price slides along the lower band and keeps going. One of those can erase ten small wins.

## What to change first

- Use a band width of 2.5 for rarer and deeper dips.
- Check that the distance to the middle band is larger than your costs.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
