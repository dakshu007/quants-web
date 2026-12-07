# Quants fees explained, cost by cost

Web page: https://quants.sh/fees
Last updated: 2026-12-07

There are five possible costs when you trade live with Quants. Only two of them go to us. Paper trading has none.

## Who gets what

| Cost | How much | Who gets it |
|---|---|---|
| Plan | $0, $15, $39 or $99 a month | Quants |
| Profit fee | 1% of net profit per closed live trade | Quants |
| Venue fee | 1.25% per trade on Pump.fun's curve, 1.25% down to 0.30% on PumpSwap | The venue, token creators and liquidity providers |
| Network fee | Small fixed amounts of SOL per transaction | Solana validators |
| Slippage | Depends on the token and your size | Nobody. It is a worse price |

Venue fees come from [Pump.fun's fee page](https://pump.fun/docs/fees), updated on 4 December 2026. They can change at any time.

## A winning trade

You buy for 1.000 SOL on the bonding curve and the price rises 40%.

| Step | SOL |
|---|---|
| You put in | 1.0000 |
| Venue fee when buying, 1.25% | −0.0125 |
| Value after a 40% rise | 1.3825 |
| Venue fee when selling, 1.25% | −0.0173 |
| Network fees, example | −0.0010 |
| You get back | 1.3642 |
| Net profit | 0.3642 |
| **Quants fee, 1% of that** | **−0.0036** |

## A losing trade

The same trade falls 20% instead. You get back about 0.779 SOL. The net result is a loss, so the **Quants fee is 0**. The venue and network fees still apply.

## Three details to know

- **Each trade counts on its own.** A loss on one trade does not reduce the fee on another.
- **The fee is taken at withdrawal.** It can be taken earlier if it reaches a large share of the balance or stays unpaid.
- **Small trades are expensive.** Network fees are fixed amounts. On 0.02 SOL they can be several percent.

## Is this cheaper than 1% per trade?

Often, but not always. If you trade rarely and pay for a plan, a bot without a monthly price can cost less. Use your own numbers in the [profit and fee calculator](https://quants.sh/tools/crypto-profit-calculator).

## Questions

### Does Quants charge a fee when I lose?

No. The profit fee applies only to trades with a net profit. Your plan, the venue fee and the network fee are separate and do not depend on the result.

### Is there a deposit or withdrawal fee?

Quants does not list one. A Solana network fee applies to each transfer, and any profit fee that is due is taken when you withdraw.

### Do I pay anything for paper trading?

No. Paper trading is free and unlimited on every plan, and no money moves.

### What does the AI assistant cost?

Each plan includes a monthly AI credit. The amounts are provisional. Use beyond it is paid from a balance you top up.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
