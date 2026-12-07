# Free backtesting software for memecoins

Web page: https://quants.sh/tools/backtest
Last updated: 2026-12-07

Pick a Solana token, choose when to buy and when to sell, and see what those rules would have done on real past prices. Costs are switched on from the start. It is free, it runs in your browser and you do not need an account.

- Price: Free, no account
- Data: Recorded Solana prices from the Quants market data service
- Candles: 5 minutes, 15 minutes and 1 hour
- History: Up to 2,000 candles per test
- Costs: 2% each way by default. You can change it

## What is backtesting?

Backtesting means running trading rules on past prices to see what would have happened. It cannot tell you what will happen next. What it does well is show you quickly, and for free, that an idea does not work.

## How to use this backtester

1. **Choose a token.** Start with one of the examples or paste a token address.
2. **Choose a candle size.** Five minutes covers about a week. One hour covers much longer.
3. **Pick an entry rule.** Each one has a single number you can move.
4. **Set your exits.** A target, a stop loss, an optional trailing stop and a time limit.
5. **Read the result after costs.** Then drag the cost slider to zero and watch how much changes.

## How the test works

- A rule may only use candles that had already closed. The buy happens at the next candle's open.
- There is one position at a time, always the same size.
- If one candle touches both the stop and the target, the stop counts.
- If the price jumps below your stop, you get the worse price.
- Single swaps can print a price thousands of times too high. Wicks that reach much further than the token's usual candle are cut back, and the tool tells you how many it changed.

## How to read the result

| Number | What it tells you |
|---|---|
| Result after costs | Total of all trades, measured in position sizes |
| Win rate | Share of trades that made money. High is not always good |
| Profit factor | Money won divided by money lost. Below 1 is a loss |
| Deepest fall | The worst drop from a high point on the way |
| Just holding | What buying once and waiting would have done |

## Four ways a backtest fools you

- **Too few trades.** Under 20 or so, you are looking at luck.
- **Too much tuning.** Move five sliders for long enough and any token looks easy. Test the final rules on a token you did not tune on.
- **Only testing survivors.** The example tokens are famous because they lived. Most new tokens do not.
- **Forgetting your own order.** The test assumes your trade does not move the price. On a thin token it will.

## What this tool does not do

It tests one token at a time on candles. The [backtester inside Quants](https://quants.sh/features/backtesting) replays recorded swaps across every token that matched your rules, which is closer to how a bot trades. Neither one can model a rug pull properly.

## Questions

### Is this backtester really free?

Yes. It runs in your browser with no account, no card and no limit on tests. The full backtester inside Quants has its own limits: three a month on Free, 30 on Starter and unlimited on Pro and Max.

### Which tokens can I test?

Any Solana token that the Quants market data service has recorded, mostly tokens that trade on Pump.fun, PumpSwap and Meteora. Paste the token's address. A brand new token will not have enough candles.

### Why are costs set to 2% each way?

Pump.fun charges 1.25% per trade on the bonding curve and on small PumpSwap coins. The rest is room for slippage and network fees. Thin tokens can cost much more, so raise it when in doubt.

### Why is my result different from a chart tool?

This test buys at the open of the candle after the signal, takes costs off both sides, and assumes the stop was hit first when one candle touches both the stop and the target. Many tools are kinder than that.

### Does a good backtest mean I will make money?

No. It means the rules fitted one token's past. Try other tokens and other periods, then run the rules on paper at live prices before you think about real money.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
