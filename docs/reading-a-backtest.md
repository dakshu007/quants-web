# How to read a backtest without fooling yourself

Web page: https://quants.sh/docs/reading-a-backtest
Last updated: 2026-12-07

A backtest answers one question: would these rules have worked on that data? This page shows what to look at first and what should make you suspicious.

## Look in this order

1. **Number of trades.** Under 30, stop here. It is too early to say anything.
2. **Result after costs.** Ignore any figure without costs.
3. **Deepest fall.** Could you have watched that without pressing Stop?
4. **Profit factor.** Money won divided by money lost.
5. **Win rate.** Last, because alone it says the least.

## What is a good result?

| Number | Weak | Worth testing on paper | Suspicious |
|---|---|---|---|
| Profit factor after costs | Below 1.1 | 1.2 to 2 | Above 3 |
| Trades | Under 30 | 100 or more | Any number, if one trade made all the profit |
| Deepest fall | Larger than the total profit | Less than half of it | None at all |

These are rough guides. They are not a promise of anything.

## Three checks that take a minute

- **Delete the best three trades.** Is it still positive?
- **Move one setting a little.** A 20% stop works and an 18% stop does not? Then neither does.
- **Try another week.** Rules that only work in one week describe that week.

## How Quants runs a backtest

- It replays recorded swaps in order, across all tokens that matched your rules.
- Costs are assumptions that you can see, not measurements.
- Recording began on 12 November 2026, so older markets are not included.
- It cannot model your own effect on the price, or a pool that disappears.

You can practise reading results with the [free backtester](https://quants.sh/tools/backtest), without an account.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
