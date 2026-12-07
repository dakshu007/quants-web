# Pump.fun launch strategy: wait for real buyers

Web page: https://quants.sh/strategy-library/pump-fun-launch
Last updated: 2026-12-07

This Pump.fun launch strategy ignores the first seconds. It waits until a young token has attracted many separate wallets and more SOL is going in than out, then takes a small position with a hard time limit.

An example to learn from, not advice. Style: New launches. Plans: All plans.

## Prompt

> On Pump.fun, buy tokens under 30 minutes old when, in the last 5 minutes, at least 25 different wallets bought, there were at least 60 swaps and net buying was above 5 SOL. Buy 0.05 SOL, 5 open at once, 10 orders an hour. Sell half at +60% and the rest at +150%. Stop at −25%. Sell after 40 minutes.

## Rules

- Tokens: Pump.fun, under 30 minutes old
- Buy when all are true: At least 25 different buyers in 5 minutes; At least 60 swaps in 5 minutes; Net buying above 5 SOL
- Size: 0.05 SOL a trade, 5 open at once, 10 orders an hour
- Sell at whichever comes first: Half at +60%, the rest at +150%; Stop loss at −25%; After 40 minutes

## Why it might work

One person can create volume. It takes more effort to look like 25 separate wallets. Net buying adds a second check: money must be arriving, not just moving around.

## How it fails

Coordinated groups can fake buyers too. And by the time 25 wallets are in, the best price is gone, so a token that stalls here falls through your stop quickly.

## What to change first

- Raise the number of buyers first. Fewer trades, but stronger ones.
- Shorten the time limit if most of your losers drift down slowly.
- Lower the second target if it is almost never reached.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
