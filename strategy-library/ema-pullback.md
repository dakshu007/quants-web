# EMA pullback strategy on two timeframes

Web page: https://quants.sh/strategy-library/ema-pullback
Last updated: 2026-12-07

An EMA pullback strategy waits for a token in an uptrend to take a breath. The trend comes from 1-hour candles. The entry comes when 5-minute RSI dips and recovers above 40.

An example to learn from, not advice. Style: Dip buying. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, buy when the price is above the 50 EMA on 1-hour candles and the 14-period RSI on 5-minute candles crosses above 40. Buy 0.1 SOL, 4 open at once. Sell half at +15%, trail the rest 10% below the top. Stop at −8%. Sell after 12 hours.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: Price is above the 50 EMA, 1-hour candles; RSI (14) crosses above 40, 5-minute candles
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: Half at +15%; Trailing stop of 10%; Stop loss at −8%; After 12 hours

## Why it might work

In an uptrend, RSI rarely falls to 30. A level of 40 catches ordinary pauses that a classic oversold rule would miss.

## How it fails

Every top begins as a pullback. The trend filter is slow, so it will still say up during the first part of a collapse.

## What to change first

- Use the 20 EMA for a trend filter that reacts sooner.
- Compare RSI levels of 35, 40 and 45.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
