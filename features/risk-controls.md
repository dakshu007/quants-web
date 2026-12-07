# A stop loss bot with limits on every position

Web page: https://quants.sh/features/risk-controls
Last updated: 2026-12-07

Quants works as a stop loss bot and a take profit bot in one. Every strategy has a size and an exit plan: a stop loss, up to ten profit targets, an optional trailing stop and a maximum holding time, plus limits on how often it can trade.

1. Set the size: Choose a fixed amount in SOL or dollars for each position.
2. Set the floor: A stop loss sells everything if the price falls too far.
3. Set the targets: Sell in parts as the price rises, with up to ten levels.
4. Set the clock: A maximum hold closes the position if nothing happens.

## What is a trailing stop?

A trailing stop follows the price up and sells when it falls by a set percentage from its highest point. If a token peaks at +80% and your trailing stop is 15%, the trigger is at +53%.

## Which limits cover the whole strategy?

Two limits keep a busy market from running away with your balance.

- Maximum open positions, from 1 to 20
- Maximum orders per hour, from 1 to 60

## Does a stop loss guarantee my price?

No. A stop loss is an instruction to sell after the price reaches a level. If liquidity disappears, as in a rug pull, the sale can fill far below it or fail.

## At a glance

- Stop loss: One level, sells the whole position
- Take profit: Up to 10 levels
- Trailing stop: Optional, with its own activation level
- Open positions: 1 to 20
- Orders per hour: 1 to 60

## Limits

- A stop is a trigger, not a guaranteed price.
- Limits reduce risk. They do not remove it.
- Rug pulls can skip past every exit you set.

## Questions

### Can I use a stop loss on Pump.fun tokens?

Yes. Every Quants strategy can carry a stop loss, including those trading Pump.fun and PumpSwap. The fill can still be worse than the stop level.

### Can I stop all my bots at once?

Yes. The app has a stop for each bot and one that stops all of them.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
