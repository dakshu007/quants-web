# A memecoin trading bot with exits built in

Web page: https://quants.sh/memecoin-trading-bot
Last updated: 2026-12-07

Most memecoin losses come from the exit: holding too long, selling too late or never selling. A memecoin trading bot carries out the exit you chose before you bought. In Quants you set targets, a stop, a trailing stop and a time limit, and every trade follows them.

## Example prompt

> Buy memecoins on PumpSwap that are less than 6 hours old when the price is up 15% in 15 minutes and at least 40 wallets bought. Use 0.1 SOL, 3 open at once. Take half off at +40%. Trail the rest 20% below the top. Stop at −15%. Two hours at most.

## At a glance

- Exits: Up to 10 profit levels, stop loss, trailing stop, time limit, indicators
- Limits: 1 to 20 open positions, 1 to 60 orders an hour
- Size: Fixed amount in SOL or dollars
- Stop: One bot or all of them, at any time
- Markets: Pump.fun and PumpSwap for live trading

## The four exits, and what each one is for

| Exit | Protects you from |
|---|---|
| Profit target | Watching a gain turn into a loss |
| Stop loss | A normal loss becoming a large one |
| Trailing stop | Selling a big winner too early |
| Time limit | Money stuck in a token that nobody trades |

You can use all four together. Whichever one is reached first ends the trade.

## Why people break their own exits

At +60% you want more. At −20% you want it back. Both feel reasonable in the moment, and both are how a plan with a small edge becomes a loss.

Writing the exit down does not make you right. It makes your results **mean** something, because every trade followed the same plan. Then you can improve the plan.

## Work out the win rate you need

| Target | Stop | Wins needed before costs | With 5% total costs |
|---|---|---|---|
| +30% | −15% | 33% | 44% |
| +50% | −20% | 29% | 36% |
| +100% | −25% | 20% | 24% |

A wide target needs fewer wins but is reached less often. The [free backtester](https://quants.sh/tools/backtest) shows you how often, on real prices.

## Size for the day it goes to zero

A stop loss is an instruction to sell. If the liquidity is gone, there is nobody to sell to. Use the [position size calculator](https://quants.sh/tools/position-size-calculator), then make the position small enough to lose.

## Questions

### Are memecoin trading bots worth it?

They are worth it if your plan is sound and you struggle to follow it. They are not worth it if you hope the bot has a plan for you. Run yours on paper for a while and look at the result after costs.

### What is a good stop loss for a memecoin?

There is no single answer. A tight stop on a token that swings 20% in a minute will be hit by noise. Try several values in the free backtester and see how often each one is hit.

### How many memecoins should a bot hold at once?

Few enough that losing all of them is acceptable. Memecoins tend to fall together, so ten positions are not ten separate risks.

### Can I use it with any memecoin?

Live trading covers Solana tokens on Pump.fun and PumpSwap by default. You can also name up to ten specific tokens for a strategy to watch.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
