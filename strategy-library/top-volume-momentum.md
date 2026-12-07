# Crypto momentum strategy on the top 50 tokens

Web page: https://quants.sh/strategy-library/top-volume-momentum
Last updated: 2026-12-07

This crypto momentum strategy limits itself to the 50 most traded tokens of the last 24 hours and buys the ones that are rising right now. It needs no indicators, and busy tokens are easier to leave.

An example to learn from, not advice. Style: Momentum. Plans: All plans.

## Prompt

> Watch the 50 most traded tokens of the last 24 hours. Buy when one is up at least 8% in 15 minutes with at least 100 swaps and 50 different buyers. Buy 0.1 SOL, 4 open at once. Sell at +18%. Stop at −8%. Sell after 2 hours.

## Rules

- Tokens: The 50 most traded tokens of the last 24 hours
- Buy when all are true: Price up at least 8% in 15 minutes; At least 100 swaps; At least 50 different buyers
- Size: 0.1 SOL a trade, 4 open at once
- Sell at whichever comes first: All at +18%; Stop loss at −8%; After 2 hours

## Why it might work

Busy tokens let you in and out closer to the price you see. Short moves in them also attract more attention, which can carry a move a little further.

## How it fails

The list is made of what was busy, not of what will rise. With an 18% target, an 8% stop and costs of 4%, you need to win about 46% of the time to break even.

## What to change first

- Narrow the list to 20 and compare.
- Raise the 8% rise. You get fewer trades and later entries.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
