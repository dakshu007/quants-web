# ADX trading strategy: only trade strong trends

Web page: https://quants.sh/strategy-library/adx-strong-trend
Last updated: 2026-12-07

ADX measures how strong a trend is, not its direction. This ADX trading strategy stays out until the reading passes 25, then buys if the fast average is above the slow one.

An example to learn from, not advice. Style: Momentum. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, on 1-hour candles, buy when ADX (14) crosses above 25 and the 9 EMA is above the 21 EMA. Buy 0.1 SOL, 3 open at once. Sell when ADX crosses below 20. Trail 15% below the top. Stop at −12%. Sell after 4 days.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: ADX (14) crosses above 25, 1-hour candles; 9 EMA is above the 21 EMA
- Size: 0.1 SOL a trade, 3 open at once
- Sell at whichever comes first: ADX crosses below 20; Trailing stop of 15%; Stop loss at −12%; After 4 days

## Why it might work

Trend rules lose most of their money in sideways markets. ADX is a direct attempt to stay out of those.

## How it fails

ADX is smoothed twice, so it is late. A short trend can be over before the reading passes 25.

## What to change first

- Test 20 and 30 as the entry level.
- Use 4-hour candles for tokens that have been around for weeks.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
