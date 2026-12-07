# PumpSwap strategy for tokens that just graduated

Web page: https://quants.sh/strategy-library/pumpswap-graduation
Last updated: 2026-12-07

When a Pump.fun token fills its bonding curve, it moves to PumpSwap. This PumpSwap strategy looks for young tokens there that keep rising after the move, when many early buyers have already had a chance to sell.

An example to learn from, not advice. Style: New launches. Plans: All plans.

## Prompt

> On PumpSwap only, buy tokens under 2 hours old when the price is up at least 12% over 10 minutes with at least 80 swaps and 40 different buyers. Buy 0.05 SOL, 5 open at once. Sell half at +40%, the rest at +100%. Stop at −20%. Trail 25% below the top once it is up 40%. Sell after 90 minutes.

## Rules

- Tokens: PumpSwap, under 2 hours old
- Buy when all are true: Price up at least 12% in 10 minutes; At least 80 swaps; At least 40 different buyers
- Size: 0.05 SOL a trade, 5 open at once, 10 orders an hour
- Sell at whichever comes first: Half at +40%, the rest at +100%; Stop loss at −20%; Trailing stop of 25%, active from +40%; After 90 minutes

## Why it might work

Only a small share of tokens graduates, so the venue is a filter on its own. Rising after the move means the first sellers were absorbed.

## How it fails

Graduation is also a popular moment to sell. Many tokens drop straight after it, and the rise you bought can be the last one.

## What to change first

- Change the 12% rise. Lower means earlier and noisier.
- Switch the trailing stop off and compare. On fast tokens it can sell too soon.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
