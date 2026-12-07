# Chaikin Money Flow strategy with a trend check

Web page: https://quants.sh/strategy-library/chaikin-money-flow
Last updated: 2026-12-07

Chaikin Money Flow asks where prices close inside each candle, weighted by volume. This strategy buys when that reading turns clearly positive while the price is above its average, so price and volume have to agree.

An example to learn from, not advice. Style: Momentum. Plans: Pro or Max.

## Prompt

> Among the 100 most traded tokens, on 15-minute candles, buy when Chaikin Money Flow (20) crosses above 0.1 and the price is above the 50 EMA. Buy 0.1 SOL, 4 open at once. Sell when Chaikin Money Flow crosses below −0.05. Take profit at +35%. Stop at −10%. Sell after one day.

## Rules

- Tokens: The 100 most traded tokens
- Buy when all are true: Chaikin Money Flow (20) crosses above 0.1, 15-minute candles; Price is above the 50 EMA
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: Chaikin Money Flow crosses below −0.05; All at +35%; Stop loss at −10%; After 24 hours

## Why it might work

Closing near the high on large volume suggests that buyers were in control until the end of the candle. Many price-only rules miss that.

## How it fails

Volume on small tokens can be wash traded, and then the indicator measures the trick.

## What to change first

- Try 0.05 and 0.15 as the entry level.
- Add a minimum number of buyers to make faked volume harder.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
