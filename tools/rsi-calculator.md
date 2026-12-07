# RSI calculator with the next price level

Web page: https://quants.sh/tools/rsi-calculator
Last updated: 2026-12-07

Paste closing prices and get the Relative Strength Index, using Wilder's method like most charts. The calculator also works backwards. It shows the next closing price that would put RSI at 30, 50 or 70.

- Price: Free, no account
- Method: Wilder's smoothing
- Period: 2 to 50, 14 by default
- Privacy: Nothing you type leaves this page

## The formula

1. For each candle, note the gain or the loss compared with the close before.
2. Average the gains and the losses over the first 14 candles.
3. After that, new average = (old average × 13 + newest value) ÷ 14.
4. RS = average gain ÷ average loss.
5. **RSI = 100 − 100 ÷ (1 + RS)**

The result is always between 0 and 100.

## What the levels mean

| RSI | Common reading | What to remember |
|---|---|---|
| Above 70 | Overbought | Strong tokens stay above 70 for hours |
| 50 | Balance point | Above it, gains have been larger than losses |
| Below 30 | Oversold | Dying tokens stay below 30 until the end |

## How to use the price levels

The three prices under the chart answer a practical question: how far would the next candle have to close for RSI to reach that level? If RSI 30 needs a 25% drop in one candle, an alert at 30 will probably not fire soon.

## RSI on memecoins

RSI(14) needs 15 closed candles before it shows anything. On 5-minute candles that is 75 minutes, which is longer than many new tokens stay active. Use it on tokens with a history, and count volume and buyers on the newest ones.

You can use RSI as an entry or an exit in Quants. Say "buy when the 5-minute RSI crosses back above 30" and [the assistant writes the rule](https://quants.sh/features/ai-strategy-builder).

## Questions

### How is RSI calculated?

Take the average gain and the average loss over the period, divide gain by loss to get RS, then RSI is 100 − 100 ÷ (1 + RS). After the first period, each new value is smoothed with the ones before it.

### Why does my chart show a slightly different RSI?

Usually because the chart has more history. Smoothing carries old prices forward, so ten extra candles at the start can move the result a little. Candle size and the price source matter too.

### Is RSI under 30 a buy signal?

Not by itself. It says recent losses were larger than recent gains. Many people wait for RSI to climb back above 30, which shows that the selling has slowed.

### Which RSI period should I use?

14 is the usual choice. A shorter period reacts faster and gives more false signals. Whatever you pick, test it on past prices instead of guessing.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
