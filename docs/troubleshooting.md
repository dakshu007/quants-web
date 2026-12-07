# Trading bot not working? Start here

Web page: https://quants.sh/docs/troubleshooting
Last updated: 2026-12-07

Most problems have an ordinary cause. Find your symptom, then work down the list.

## My strategy never buys

1. **The rules are too strict together.** All entry rules must be true at once. Remove one and see what changes.
2. **The age rule hides everything.** A token under 10 minutes old cannot have a 21-period average on 5-minute candles.
3. **The limits are full.** With five positions open and a limit of five, nothing new is bought.
4. **The market is quiet.** Ask the assistant how many tokens match right now.

## An order says it has no price

There was no recent trade to use. This happens on tokens that stopped trading. The order is dropped and no money moves.

## Live results are worse than paper

Expect that. Live trades pay venue fees, network fees and slippage, and some fail. If the gap is larger than about 5% per trade, your positions are probably too big for the tokens you trade.

## My stop loss sold far below its level

The price jumped past it, or the first attempts to sell failed. A stop is an instruction to sell, not a guaranteed price.

## I cannot sign in

- Unlock the wallet and reload the page.
- Check that you are on the right address before you sign.
- Try another browser, without other wallet extensions switched on.

## What to send to support

Write to [support](https://quants.sh/contact) with the name of the strategy, the time and what you expected to happen. A screenshot helps.

**Never send a seed phrase or a private key.** We do not need them and will never ask.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
