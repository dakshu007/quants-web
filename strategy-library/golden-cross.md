# Golden cross trading strategy on the 1-hour chart

Web page: https://quants.sh/strategy-library/golden-cross
Last updated: 2026-12-07

A golden cross happens when the 50-period average rises above the 200-period one. This golden cross trading strategy uses 1-hour candles, so a token needs more than eight days of history before it can qualify.

An example to learn from, not advice. Style: Trend following. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, on 1-hour candles, buy when the 50 SMA crosses above the 200 SMA. Buy 0.2 SOL, 3 open at once. Trail 25% below the top. Sell when the 50 SMA crosses below the 200 SMA. Stop at −18%. Sell after 30 days.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: 50 SMA crosses above the 200 SMA, 1-hour candles
- Size: 0.2 SOL a trade, 3 open at once
- Sell at whichever comes first: 50 SMA crosses below the 200 SMA; Trailing stop of 25%; Stop loss at −18%; After 30 days

## Why it might work

The 200-hour average needs history, so every token that qualifies has already survived for more than a week. Most never do.

## How it fails

It is very late by design. The signal often comes after a large part of the move, and there are few trades to judge it by.

## What to change first

- Test a 20/100 pair for earlier entries.
- Do not judge it on fewer than 30 trades. That can take a long time.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
