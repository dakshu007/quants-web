# Trading bot indicators you can turn into real rules

Web page: https://quants.sh/features/technical-indicators
Last updated: 2026-12-07

Quants includes more than 40 trading bot indicators, including RSI, MACD, Bollinger Bands, moving averages and SuperTrend. Combine up to six conditions on one strategy to decide when to buy, and use indicators again to decide when to sell. Free has basic indicators, Starter adds RSI, and Pro and Max have all of them.

1. Name the indicator: For example, the 14-period RSI on 5-minute candles.
2. Choose the trigger: Crosses above, crosses below, is above or is below.
3. Combine conditions: Up to six entry conditions, and all of them must hold.
4. Add an exit: Sell the whole position when any indicator exit is true.

## Which indicators are included?

The library covers the main families traders use.

- Trend: SMA, EMA, SuperTrend, Ichimoku, ADX, Aroon, Parabolic SAR
- Momentum: RSI, Stochastic, MACD, CCI, ROC, Williams %R
- Volatility: Bollinger Bands, Keltner, Donchian, ATR
- Volume: VWAP, OBV, money flow index, Chaikin money flow

## Do indicators work on new tokens?

They need history. A 14-period RSI on 5-minute candles needs more than an hour of trading before it means anything. For very new tokens, volume and buyer counts are usually more useful.

## At a glance

- Indicators: More than 40 on Pro and Max
- Timeframes: 1m, 5m, 15m, 1h, 4h, 1d
- Entry conditions: Up to 6, all must hold
- Triggers: Crosses above, crosses below, above, below
- Exits: Any one indicator condition can close the position

## Limits

- Indicators describe past prices. They do not predict the next one.
- Tokens with too few traded candles are skipped.
- Thinly traded tokens produce noisy signals.

## Questions

### Can I build an RSI bot for Solana?

Yes. Describe it in one sentence, such as: buy when the 14-period RSI on 5-minute candles crosses above 30. Then add a size, a stop loss and a maximum hold.

### Can I mix indicators with volume rules?

Yes. Indicator conditions and activity rules such as volume or number of buyers can be used in the same strategy.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
