# Swing trading strategy for a crypto watchlist

Web page: https://quants.sh/strategy-library/watchlist-swing
Last updated: 2026-12-07

This swing trading strategy ignores the rest of the market. You name up to ten tokens you understand, and the bot buys pullbacks in them on the 4-hour chart and holds for days.

An example to learn from, not advice. Style: Risk first. Plans: Pro or Max.

## Prompt

> Only trade these tokens: [paste up to 10 token addresses]. On 4-hour candles, buy when RSI (14) crosses above 40 and the price is above the 100 EMA. Buy 0.2 SOL, 3 open at once. Sell half at +25% and the rest at +60%. Stop at −15%. Sell after 14 days.

## Rules

- Tokens: Up to 10 tokens that you name
- Buy when all are true: RSI (14) crosses above 40, 4-hour candles; Price is above the 100 EMA
- Size: 0.2 SOL a trade, 3 open at once
- Sell at whichever comes first: Half at +25%, the rest at +60%; Stop loss at −15%; After 14 days

## Why it might work

You choose the tokens once, with time to think. Fewer and longer trades mean fees take a smaller share.

## How it fails

Ten tokens on one chain tend to fall on the same day. And a token that you like is the hardest one to judge.

## What to change first

- Swap a token only when you have written down the reason.
- Use 1-hour candles if you get no signals for weeks.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
