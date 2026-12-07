# MACD trading strategy with a trend filter

Web page: https://quants.sh/strategy-library/macd-momentum
Last updated: 2026-12-07

A plain MACD trading strategy gives many false signals. This one takes a MACD cross only when the price is also above its 50-period average, so it trades with the trend and skips bounces in a downtrend.

An example to learn from, not advice. Style: Momentum. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, on 15-minute candles, buy when the MACD line crosses above its signal line and the price is above the 50 EMA. Buy 0.1 SOL, 4 open at once. Sell when MACD crosses back below its signal line. Take profit at +30%. Stop at −10%. Sell after 24 hours.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: MACD (12, 26, 9) crosses above its signal line, 15-minute candles; Price is above the 50 EMA
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: MACD crosses below its signal line; All at +30%; Stop loss at −10%; After 24 hours

## Why it might work

MACD compares a fast average with a slow one, so a cross means that the recent move is speeding up. The 50 EMA makes sure the bigger move points the same way.

## How it fails

Averages are slow. On a sharp spike the signal can arrive near the top.

## What to change first

- Remove the MACD exit and rely on the stop and target. Compare both.
- Test 5-minute candles only with higher cost assumptions.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
