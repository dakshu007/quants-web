# Trading strategy rules: the full reference

Web page: https://quants.sh/docs/strategy-rules
Last updated: 2026-12-07

This page lists every rule you can use and the range it accepts. You never have to type these by hand. It helps to know what is possible before you ask.

## Which tokens

| Rule | Range |
|---|---|
| Venue | Pump.fun, PumpSwap, Meteora pools. Live trading: Pump.fun and PumpSwap by default |
| Named tokens | Up to 10 addresses |
| Most traded | The top 1 to 200 by 24-hour volume |
| Maximum age | 1 to 360 minutes since the first recorded trade |
| Minimum liquidity | Any dollar amount. Tokens with unknown liquidity are skipped |
| Starting liquidity | Up to 4 ranges in SOL |

## When to buy

You need at least one of these. If you set several, **all** of them must be true.

| Rule | Range |
|---|---|
| Window to measure | 1 to 180 minutes |
| Volume | Minimum dollars in the window |
| Swaps | Minimum number of trades |
| Buyers | Minimum number of different wallets that bought |
| Net buying | Minimum SOL, buys minus sells |
| Price rise | Up to +300% over the window |
| Price fall | Up to −100%. Cannot be combined with a price rise |
| RSI cross | Any level from 1 to 99, period 2 to 50 |
| Indicator conditions | Up to 6 |

A price move needs at least six trades in the window. It compares the middle price of the last third with that of the first third, so one odd trade cannot trigger it.

## Indicator conditions

Each condition compares an indicator with a number or with another indicator.

- **Comparisons:** crosses above, crosses below, is above, is below.
- **Timeframes:** 1m, 5m, 15m, 1h, 4h and 1d. Each condition can use its own.
- **Example:** "9 EMA crosses above 21 EMA on 5m, and price is above 50 EMA on 1h".

Free includes basic indicators, Starter adds RSI, and Pro and Max include [all of them](https://quants.sh/features/technical-indicators).

## How much

| Rule | Range |
|---|---|
| Amount per trade | In SOL from 0.001, or in dollars from $1 |
| Open positions | 1 to 20 at once |
| Orders per hour | 1 to 60 |

## When to sell

Whichever exit is reached first closes the position, or that part of it.

| Rule | Range |
|---|---|
| Take profit | Up to 10 levels. The parts must add up to 100% |
| Stop loss | One level. Sells everything |
| Trailing stop | A distance from the highest price, with an optional starting gain |
| Maximum hold | From 1 second to one year |
| Indicator exit | Sells everything when **any one** of them is true |

## What a strategy cannot do

- It cannot sell short. Every position starts with a buy.
- It cannot add to a position it already has.
- It cannot have several stop loss levels.
- It cannot run custom code. For that, see [Python bots](https://quants.sh/docs/api-and-mcp).

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
