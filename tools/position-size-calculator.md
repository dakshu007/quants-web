# Crypto position size calculator

Web page: https://quants.sh/tools/position-size-calculator
Last updated: 2026-12-07

Enter your balance, how much of it you are willing to lose on one trade, and where your stop loss sits. The calculator tells you how much to buy, and how far your own order would move the pool.

- Price: Free, no account
- Works for: Any token or exchange
- Extra: Price impact for a standard liquidity pool
- Privacy: Nothing you type leaves this page

## The formula

**Position size = balance × risk ÷ (stop distance + costs)**

Take a $500 balance and 2% risk. You are willing to lose $10. If your stop is 20% away and fees plus slippage come to 4%, each dollar you buy can lose 24 cents. So you buy about $41.67.

A wider stop means a smaller position, not a bigger loss. That is the whole point of sizing.

## Why small risk survives

| Risk per trade | Losses in a row to halve your balance |
|---|---|
| 1% | 69 |
| 2% | 35 |
| 5% | 14 |
| 10% | 7 |
| 25% | 3 |

A strategy that wins 40% of the time will lose seven in a row fairly often. At 10% risk, that is half your money.

## Memecoins are different

On a large token, a stop loss usually fills near its price. On a new memecoin, the liquidity can disappear and there is nobody to sell to. Then your real loss is the entire position, whatever the stop said.

So use two limits. Let the formula set the size, then cap it at an amount you could lose completely without it mattering.

## Set it once, then stop deciding

Sizes drift when you decide them one trade at a time. In Quants you [write the size into the rules](https://quants.sh/features/risk-controls), along with the most positions open at once and the most orders in an hour. The bot then uses the same numbers every time.

## Questions

### What is the formula for position size?

Money at risk divided by the loss per dollar if the stop is hit. With $500, 2% risk and a 20% stop plus 4% costs, that is $10 divided by 0.24, or about $41.67.

### How much should I risk per trade?

Many traders use 1% or 2% of their balance. On new memecoins a stop loss can fail, so treat the whole position as the amount at risk and keep it small enough to lose.

### Why add fees to the stop loss?

Because you pay them when you lose too. A 20% stop with 4% of costs is a 24% loss. Leaving costs out makes every position a little too big.

### What is price impact?

How far your own order moves the price. In a standard pool, buying with $200 against $20,000 on that side gives you an average price about 1% worse.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
