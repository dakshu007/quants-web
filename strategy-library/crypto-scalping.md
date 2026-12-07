# Crypto scalping strategy, with the costs shown

Web page: https://quants.sh/strategy-library/crypto-scalping
Last updated: 2026-12-07

A crypto scalping strategy takes small profits many times. It is also the style that fees hurt most. This version trades only very busy tokens, and the break-even numbers below tell you what it has to achieve.

An example to learn from, not advice. Style: Risk first. Plans: All plans.

## Prompt

> Among the 20 most traded tokens, buy when one is up at least 3% in 3 minutes with at least 80 swaps and 40 different buyers. Buy 0.1 SOL, 3 open at once, 20 orders an hour. Sell at +8%. Stop at −5%. Sell after 15 minutes.

## Rules

- Tokens: The 20 most traded tokens
- Buy when all are true: Price up at least 3% in 3 minutes; At least 80 swaps; At least 40 different buyers
- Size: 0.1 SOL a trade, 3 open at once, 20 orders an hour
- Sell at whichever comes first: All at +8%; Stop loss at −5%; After 15 minutes

## Why it might work

Short holds avoid most of the sudden collapses, and very busy tokens fill close to the price you see.

## How it fails

With costs of 3% per round trip, a win is +5% and a loss is −8%. You then need to win about 62% of the time just to break even. Most scalping ideas fail here.

## What to change first

- Only trade tokens on PumpSwap's lower fee levels.
- Raise the target to 12% and look at the break-even win rate again.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
