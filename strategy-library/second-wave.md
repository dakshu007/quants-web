# Second wave strategy: buy when a token wakes up

Web page: https://quants.sh/strategy-library/second-wave
Last updated: 2026-12-07

Many tokens jump, collapse and are forgotten. A few recover. This second wave strategy waits for a young token to calm down and turn upwards again, using a moving average cross that needs some history first.

An example to learn from, not advice. Style: New launches. Plans: Pro or Max.

## Prompt

> On Pump.fun and PumpSwap, for tokens under 6 hours old: buy when the 9 EMA crosses above the 21 EMA on 5-minute candles and at least 40 different wallets bought in the last 15 minutes. Buy 0.05 SOL, 5 open at once. Sell half at +50%, trail the rest 20% below the top. Stop at −15%. Sell after 2 hours.

## Rules

- Tokens: Pump.fun and PumpSwap, under 6 hours old
- Buy when all are true: 9 EMA crosses above the 21 EMA on 5-minute candles; At least 40 different buyers in 15 minutes
- Size: 0.05 SOL a trade, 5 open at once, 10 orders an hour
- Sell at whichever comes first: Half at +50%; Trailing stop of 20%; Stop loss at −15%; After 2 hours

## Why it might work

A 21-period average needs nearly two hours of 5-minute candles. So the rule skips the launch by itself, and it only fires if buyers come back.

## How it fails

A dead token can bounce once on very little money. The buyer count is there to filter those out, and it will not catch all of them.

## What to change first

- Test 5/13 for earlier entries and 12/26 for calmer ones.
- Raise the buyer count if you catch too many small bounces.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
