# Stochastic RSI strategy inside an uptrend

Web page: https://quants.sh/strategy-library/stochastic-rsi-reversal
Last updated: 2026-12-07

Stochastic RSI reacts faster than RSI and gives many more signals. This Stochastic RSI strategy accepts them only while the 1-hour trend is up, which removes most attempts to catch a falling token.

An example to learn from, not advice. Style: Dip buying. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, buy when the Stochastic RSI %K line crosses above 20 on 5-minute candles while the price is above the 50 EMA on 1-hour candles. Buy 0.1 SOL, 4 open at once. Sell when %K crosses above 80. Take profit at +15%. Stop at −7%. Sell after 4 hours.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: Stochastic RSI %K crosses above 20, 5-minute candles; Price is above the 50 EMA, 1-hour candles
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: %K crosses above 80; All at +15%; Stop loss at −7%; After 4 hours

## Why it might work

Two time frames do two jobs. The slow one picks the direction, and the fast one picks the moment.

## How it fails

It trades a lot. If a typical win is 6% and costs are 4%, most of the edge goes to fees.

## What to change first

- Move the fast signal to 15-minute candles to halve the number of trades.
- Raise the target and drop the %K exit.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
