# Paper trading guide: run a strategy on live prices

Web page: https://quants.sh/docs/paper-trading-guide
Last updated: 2026-12-07

On paper, your strategy does everything it would do live, except move money. This guide covers deploying, watching and judging a paper run.

## Start a paper run

1. Open the strategy and press **Deploy**.
2. Choose paper. You will not be asked for a wallet balance.
3. The strategy starts checking the market about every 20 seconds.

One strategy can have one run at a time. To run a new version, stop the old one first.

## Read the order list

| Status | Meaning |
|---|---|
| Waiting | The order was created but has no price yet |
| Open | The position is running and its exits are being watched |
| Closed | Sold. The reason is shown next to it |
| No price | There was no recent trade to use as a price, so it was dropped |

## What paper leaves out

Paper fills have **no fees, no slippage and no failed trades**. Live trades have all three. Before you judge a run, subtract at least the venue fee on both sides. That is about 2.5% per trade on Pump.fun's bonding curve.

## Stop a run

Press **Stop**. Orders that have not filled are cancelled, and open positions are closed at the last known price.

## When is it enough?

- At least 30 trades, better 100.
- At least one bad day for the market.
- Still positive after costs and without the three best trades.

If all three hold, read [how live trading works](https://quants.sh/how-live-trading-works) before you decide anything.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
