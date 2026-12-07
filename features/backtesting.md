# Solana backtesting on recorded swaps

Web page: https://quants.sh/features/backtesting
Last updated: 2026-12-07

Solana backtesting on Quants replays your strategy against recorded swaps in a simulated account. You see the net result, win rate, profit factor, maximum drawdown and every trade, so you can drop a weak idea before it costs you anything.

1. Pick a strategy: Use any saved version with rules that can be replayed.
2. Choose the period: Quants replays the recorded swaps in order.
3. Read the result: Start with drawdown and number of trades, not the profit.
4. Change one thing: Adjust a rule, save a version and compare.

## What does a backtest show?

Each run produces the numbers you need to judge a strategy, plus the list of trades behind them.

- Net result and return
- Number of trades and win rate
- Profit factor, which is total wins divided by total losses
- Maximum drawdown, the largest fall from a peak
- Why each position closed

## How much should I trust it?

Treat a good backtest as a reason to try paper trading, not as a forecast. A strategy that only works with one exact setting, or because of one lucky trade, is usually overfitted.

## Are fees and slippage included?

Latency, price impact and fees are modelled as assumptions. Real trades can cost more, especially in tokens with little liquidity.

## At a glance

- Data: Recorded Solana swaps
- History: Recent. Recording started in November 2026
- Output: Return, win rate, profit factor, drawdown, trade list
- Costs: Modelled as assumptions
- Plans: Free: 3 a month on 7 days of data. Starter: 30 a month. Pro and Max: unlimited

## Limits

- History is short, so results cover few market conditions.
- Rug pulls, where liquidity is suddenly removed, are not modelled.
- Only some rule types and venues can be replayed.

## Questions

### Can I backtest a Pump.fun strategy?

Yes, for rule types that can be replayed and for dates in the recorded history. Quants tells you when a strategy cannot be tested.

### How many backtests can I run for free?

Three a month on the last 7 days of data. Starter has 30 a month on full history, and Pro and Max are unlimited. Paper trading is unlimited on every plan.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
