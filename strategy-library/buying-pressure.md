# Buying pressure strategy based on net SOL

Web page: https://quants.sh/strategy-library/buying-pressure
Last updated: 2026-12-07

This buying pressure strategy adds up all SOL used to buy a token, subtracts all SOL from selling, and acts only when the difference is large. It looks at the direction of the money, which plain volume cannot show.

An example to learn from, not advice. Style: New launches. Plans: All plans.

## Prompt

> On Pump.fun and PumpSwap, buy tokens under 3 hours old when net buying over the last 15 minutes is at least 20 SOL and at least 30 different wallets bought. Buy 0.05 SOL, 4 open at once. Sell at +45%. Stop at −18%. Sell after one hour.

## Rules

- Tokens: Pump.fun and PumpSwap, under 3 hours old
- Buy when all are true: Net buying of at least 20 SOL in 15 minutes; At least 30 different buyers
- Size: 0.05 SOL a trade, 4 open at once
- Sell at whichever comes first: All at +45%; Stop loss at −18%; After 60 minutes

## Why it might work

In a pool, the price moves because of net flow. Twenty SOL of net buying has already moved it, and 30 wallets suggest that it was not one person.

## How it fails

Net flow is history. One large holder can sell everything in the next second, and you will have bought right before it.

## What to change first

- Scale the 20 SOL with the age you allow. Older tokens need more.
- Shorten the window to 5 minutes for a faster, noisier signal.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
