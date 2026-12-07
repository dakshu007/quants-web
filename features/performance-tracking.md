# Trading bot performance you can trace to a rule

Web page: https://quants.sh/features/performance-tracking
Last updated: 2026-12-07

Quants tracks trading bot performance for each strategy, on paper and live. You see the balance over time, drawdown, win rate, open positions and every order, along with the rule that opened or closed it.

1. Run a strategy: Paper and live results are recorded separately.
2. Open Performance: See the balance curve, drawdown and daily results.
3. Find the cause: Open a trade to see which rule closed it.
4. Improve one rule: Save a new version and compare it with the old one.

## Which numbers matter most?

Start with maximum drawdown and the number of trades. A high win rate can still lose money if the losses are larger than the wins, so read it next to profit factor.

## Are paper and live results mixed?

No. Paper and live are labelled and kept apart, because paper fills leave out fees and slippage.

## At a glance

- Results: Balance, drawdown, daily results, win rate
- Breakdown: By strategy
- Trades: Every order with its status and reason
- Positions: Open positions in one view
- Modes: Paper and live, labelled separately

## Limits

- Past results, real or simulated, do not predict future results.
- A handful of trades is too few to judge a strategy.
- Live prices can move between an order and its fill.

## Questions

### Can I see why a bot sold?

Yes. Each closed position shows the rule that ended it, such as the stop loss, a profit target or the maximum hold.

### Can I compare two strategies?

Yes. Results are broken down by strategy so you can see which one is helping and which one is not.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
