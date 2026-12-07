# Crypto profit calculator with trading bot fees

Web page: https://quants.sh/tools/crypto-profit-calculator
Last updated: 2026-12-07

Enter your trade size, how often you trade and how often you win. The calculator shows what Axiom, Trojan, BONKbot, GMGN, Maestro and Quants would charge for that month, and what you would keep.

- Price: Free, no account
- Compares: Six Solana bots
- Includes: Venue fees on both sides, bot fees and plan price
- Leaves out: Slippage, network fees, cashback and referral discounts

## Where the rates come from

| Bot | Rate used here | Source |
|---|---|---|
| Axiom | 0.95% per trade, its first level | [Axiom fees](https://docs.axiom.trade/getting-started/fees/axiom-fees) |
| Trojan | 1% per trade | [Trojan FAQ](https://docs.trojan.com/faqs) |
| BONKbot | 1% per swap | [BONKbot fees](https://docs.bonkbot.io/fee-structure) |
| GMGN | 1% per transaction | [GMGN fees](https://docs.gmgn.ai/index/gmgn-fees-settings) |
| Maestro | 1% per buy and sell | [Maestro monetization](https://docs.maestro.trade/monetization) |
| Quants | 1% of net profit, plus the plan | [Quants pricing](https://quants.sh/pricing) |

We make Quants, so check the sums. The formulas are below.

## How the numbers are worked out

- **Fee per trade:** trade size times the rate when you buy, plus the sale value times the rate when you sell.
- **Profit fee:** for each winning trade, the profit after venue fees times 1%. Losing trades add nothing.
- **What you keep:** your result after venue fees, minus the bot's fee and any plan price.

## Two things people get wrong

**They count the fee once.** You pay to get in and again to get out.

**They forget losing trades.** A bot that charges per trade takes the same cut when you lose. At a 40% win rate, more than half of its income comes from your losing trades.

## Break-even on one trade

| Cost each way | Price rise needed to break even |
|---|---|
| 1.25% | 2.5% |
| 1.70% | 3.5% |
| 2.00% | 4.1% |
| 2.25% | 4.7% |
| 3.00% | 6.3% |

## Questions

### How is the Quants fee worked out?

Quants takes 1% of the net profit of each winning trade, after venue and network fees, and nothing on a losing trade. A paid plan adds its monthly price. The calculator counts both.

### Is a profit-only fee always cheaper?

No. If you place only a few small trades a month, a paid Quants plan can cost more than 1% per trade. Change the plan and the number of trades to see where it flips.

### Why is cashback left out?

Cashback depends on your volume, rank and referral code, and each bot counts it differently. If you get some, take it off that bot's fee yourself.

### What is a 1% fee per trade really?

You pay it on the way in and on the way out, so it is about 2% of the position. Add the venue's 1.25% each way on Pump.fun and the price has to rise about 4.7% before you are even.

### Where do the rates come from?

From the documentation of each product, read on 7 December 2026 and linked on this page. Rates change, so check before you decide.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
