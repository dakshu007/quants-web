# Accumulation strategy: slow buyers over one hour

Web page: https://quants.sh/strategy-library/steady-accumulation
Last updated: 2026-12-07

Most launch strategies chase speed. This accumulation strategy does the opposite. It looks for tokens that many wallets keep buying over a full hour, which is harder to fake than five busy minutes.

An example to learn from, not advice. Style: New launches. Plans: All plans.

## Prompt

> On Pump.fun and PumpSwap, buy tokens under 6 hours old when, over the last 60 minutes, there were at least 150 different buyers, at least 400 swaps and net buying above 15 SOL. Buy 0.1 SOL, 3 open at once, 4 orders an hour. Sell a third at +40%, a third at +100% and the rest at +200%. Stop at −25%. Sell after 6 hours.

## Rules

- Tokens: Pump.fun and PumpSwap, under 6 hours old
- Buy when all are true: At least 150 different buyers in 60 minutes; At least 400 swaps; Net buying above 15 SOL
- Size: 0.1 SOL a trade, 3 open at once, 4 orders an hour
- Sell at whichever comes first: A third each at +40%, +100% and +200%; Stop loss at −25%; After 6 hours

## Why it might work

Keeping a crowd for an hour costs real money to fake. Tokens that manage it have usually survived their first wave of selling.

## How it fails

You enter late on purpose. Sometimes the hour of buying was the entire life of the token, and interest is already fading.

## What to change first

- Compare 100, 150 and 250 buyers.
- Try a trailing stop instead of the third target.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
