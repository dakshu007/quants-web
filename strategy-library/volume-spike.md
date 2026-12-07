# Volume spike trading strategy for Solana tokens

Web page: https://quants.sh/strategy-library/volume-spike
Last updated: 2026-12-07

A volume spike trading strategy buys when a token suddenly trades far more than nothing. It is the simplest strategy in this library and a good first one to read, change and test.

An example to learn from, not advice. Style: New launches. Plans: All plans.

## Prompt

> Buy tokens on Pump.fun and PumpSwap that are under 30 minutes old when, in the last 10 minutes, they have at least $5,000 of volume, 20 swaps and 5 different buyers. Buy 0.05 SOL, 5 open at once, 10 orders an hour. Sell half at +50% and the rest at +100%. Stop at −20%. Sell after 30 minutes.

## Rules

- Tokens: Pump.fun and PumpSwap, under 30 minutes old
- Buy when all are true: At least $5,000 of volume in 10 minutes; At least 20 swaps; At least 5 different buyers
- Size: 0.05 SOL a trade, 5 open at once, 10 orders an hour
- Sell at whichever comes first: Half at +50%, the rest at +100%; Stop loss at −20%; After 30 minutes

## Why it might work

Attention arrives as volume. The rule reacts to what is happening now and needs no price history.

## How it fails

Volume says nothing about direction. A crowd selling also makes a spike. Five buyers is a low bar, and a small group can reach it.

## What to change first

- Add a net buying rule so that selling pressure does not count.
- Raise the number of buyers to 20 and see how many trades are left.
- Compare a 10-minute window with a 3-minute one.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
