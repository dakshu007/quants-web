# RSI strategy: buy the dip on the way back up

Web page: https://quants.sh/strategy-library/rsi-dip-buy
Last updated: 2026-12-07

Buying as soon as RSI falls below 30 means buying while the price is still falling. This RSI strategy waits until RSI climbs back above 30, so the selling has at least slowed down.

An example to learn from, not advice. Style: Dip buying. Plans: Starter, Pro or Max.

## Prompt

> On Pump.fun and PumpSwap, buy when the 14-period RSI on 5-minute candles crosses back above 30 and at least 30 different wallets bought in the last 15 minutes. Buy 0.05 SOL, 5 open at once. Sell at +20%, or when RSI crosses above 70. Stop at −10%. Sell after 2 hours.

## Rules

- Tokens: Pump.fun and PumpSwap
- Buy when all are true: RSI (14) crosses above 30, 5-minute candles; At least 30 different buyers in 15 minutes
- Size: 0.05 SOL a trade, 5 open at once, 10 orders an hour
- Sell at whichever comes first: All at +20%; RSI crosses above 70; Stop loss at −10%; After 2 hours

## Why it might work

Sharp falls often overshoot because people sell in panic. The cross back above 30 is a simple sign that it has eased.

## How it fails

A token that is dying gives the same signal many times on its way to zero. The stop loss matters more here than the entry.

## What to change first

- Compare levels of 25, 30 and 35.
- Only trade tokens whose 1-hour trend is up. See the EMA pullback strategy.
- Try 15-minute candles for fewer, calmer signals.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
