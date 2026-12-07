# Buy the dip strategy for sudden crypto drops

Web page: https://quants.sh/strategy-library/buy-the-dip
Last updated: 2026-12-07

Sometimes one large sale pushes a healthy token down for a few minutes. This buy the dip strategy looks for a fall of at least 25% in a token that still has plenty of liquidity and buyers, and then aims for part of the way back.

An example to learn from, not advice. Style: Dip buying. Plans: All plans.

## Prompt

> On PumpSwap, buy when the price has fallen at least 25% in 10 minutes, the token has at least $75,000 of liquidity, and at least 40 different wallets bought in those 10 minutes. Buy 0.1 SOL, 3 open at once. Sell half at +12% and the rest at +25%. Stop at −15%. Sell after 60 minutes.

## Rules

- Tokens: PumpSwap, at least $75,000 of liquidity
- Buy when all are true: Price down at least 25% in 10 minutes; At least 40 different buyers in the same 10 minutes
- Size: 0.1 SOL a trade, 3 open at once
- Sell at whichever comes first: Half at +12%, the rest at +25%; Stop loss at −15%; After 60 minutes

## Why it might work

One seller in a hurry moves the price further than the news deserves. Other buyers arriving during the fall suggest that not everybody is leaving.

## How it fails

You cannot tell a panic sale from the beginning of the end. A developer selling looks exactly the same for the first ten minutes.

## What to change first

- Raise the liquidity minimum before anything else.
- Wait for a 35% fall and compare.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
