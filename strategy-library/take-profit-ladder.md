# Take profit strategy: a ladder with a runner

Web page: https://quants.sh/strategy-library/take-profit-ladder
Last updated: 2026-12-07

This take profit strategy sells in four steps. The first one returns most of your stake. The last one leaves a small piece that can run a long way, protected by a trailing stop.

An example to learn from, not advice. Style: Risk first. Plans: All plans.

## Prompt

> On Pump.fun and PumpSwap, buy tokens under 2 hours old when at least 40 different wallets bought in 10 minutes and net buying is above 8 SOL. Buy 0.05 SOL, 6 open at once. Sell 40% at +60%, 25% at +120%, 20% at +250% and 15% at +600%. Trail 35% below the top once it is up 60%. Stop at −30%. Sell after 8 hours.

## Rules

- Tokens: Pump.fun and PumpSwap, under 2 hours old
- Buy when all are true: At least 40 different buyers in 10 minutes; Net buying above 8 SOL
- Size: 0.05 SOL a trade, 6 open at once
- Sell at whichever comes first: 40% at +60%, 25% at +120%, 20% at +250%, 15% at +600%; Trailing stop of 35%, active from +60%; Stop loss at −30%; After 8 hours

## Why it might work

Selling 40% at +60% returns 64% of what you put in. After that, a collapse costs much less, and you can afford patience with the rest.

## How it fails

Most trades never reach the first step. The stop is wide, so a run of losers costs more than it would in tighter strategies.

## What to change first

- Sell 63% at +60% if you want your full stake back at the first step.
- Check how often +600% is ever reached. If never, move it down.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
