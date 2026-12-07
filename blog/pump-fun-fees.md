# Pump.fun fees in 2026: what a trade or a bot really costs

Web page: https://quants.sh/blog/pump-fun-fees
Last updated: 2026-12-07

By the Quants team. Updated 2026-12-07.

**The short answer:** Pump.fun fees are 1.25% of every trade on the bonding curve, and 1.25% falling to 0.30% on PumpSwap as a coin grows. You pay when you buy and when you sell. With a bot or website fee on top, the price often has to rise 3% to 5% before you break even.

Fees decide more Pump.fun trades than people think. This guide shows what Pump.fun takes, what a bot adds, and how far a price has to rise before you have made anything. Then it shows how to find out whether your idea survives those costs without paying them.

## How much are Pump.fun fees?

Start with what the venue takes. These come from [Pump.fun's fee page](https://pump.fun/docs/fees), updated on 4 December 2026:

| Where you trade | Venue fee per trade |
|---|---|
| On the bonding curve | 1.25% |
| On PumpSwap, small coin | 1.25% |
| On PumpSwap, as the coin grows | Falls in steps to 0.30% |
| Extra fee on Pump.fun's own website and app | 0.45% (0.40% with a referral) |

That last fee started on 17 October 2026. Pump.fun says it does not apply to trades placed through other interfaces, though those usually charge their own.

Now add the bot and count both directions, because you pay to get in and to get out:

| How you trade on the curve | Total each way | Price rise needed to break even |
|---|---|---|
| Pump.fun website | 1.70% | 3.5% |
| Bot with a 1% fee per trade | 2.25% | 4.7% |
| Bot with a fee on profit only | 1.25% | 2.5%, then the fee on any profit |

None of this includes network priority fees or **slippage**, the gap between the price you expect and the price you get. On a small coin, slippage can be the largest cost of all.

## What is a Pump.fun trading bot?

A Pump.fun trading bot is software that watches Pump.fun tokens and buys or sells them automatically when your conditions are met. You choose the conditions. The bot checks them around the clock and acts without hesitation or boredom.

There are four common types:

| Type | What it does | Main weakness |
|---|---|---|
| Sniper | Buys in the first moments after launch | You compete with professionals on speed |
| Copy trader | Repeats the trades of wallets you follow | You arrive after them, at a worse price |
| Volume bot | Trades back and forth to make a token look busy | Can be market manipulation. Avoid it |
| Rules bot | Buys and sells when measurable conditions hold | Only as good as the rules you write |

## How does trading on Pump.fun work?

Every new Pump.fun coin starts on a **bonding curve**. That is a formula that sets the price from how much has been bought. Each buy pushes the price up and each sell pushes it down. There is no order book, and [bigger trades get a worse price](https://pump.fun/docs/bonding-curve).

When the coin's market value reaches a set level, it **graduates**. The curve closes and the liquidity moves automatically to PumpSwap, where trading continues in a normal pool.

This matters for a bot in two ways:

- **Your own order moves the price.** On a young coin, buying 1 SOL can cost noticeably more per token than buying 0.05 SOL.
- **Young coins have almost no history.** Indicators such as RSI need past prices, so volume and the number of buyers tell you more in the first minutes.

## Do Pump.fun bots actually make money?

Some traders do. Be careful with the statistics, though.

[CoinGecko looked at wallets](https://www.coingecko.com/research/publications/pump-fun-traders-are-making-a-comeback) trading on Pump.fun and PumpSwap. In June 2025, only 30% of active wallets finished the month in profit. By April 2026 that had risen to 73%. It sounds wonderful until you read the details:

- About nine in ten of the profitable wallets made $500 or less that month.
- Only sold positions were counted. A wallet full of worthless unsold tokens could still appear profitable.
- Bot and wash trading were not filtered out.

Costs are where most ideas fail. One developer who tested six versions of a Pump.fun bot over 517 paper trades [reported that costs ate every edge](https://www.reddit.com/r/algotradingcrypto/comments/1y70i72/i_built_a_pumpfun_memecoin_bot_tested_6_versions/).

The useful question is not "do bots make money?" It is "do **my rules** make money after costs?" You can answer that without spending any.

## What rules should a Pump.fun bot have?

Every bot needs four decisions. If one is missing, it is not finished.

| Decision | Example |
|---|---|
| Which tokens | Pump.fun and PumpSwap, under 30 minutes old |
| When to buy | At least $5,000 of volume, 20 swaps and 5 different buyers in 10 minutes |
| How much | 0.05 SOL a trade, no more than 5 open at once |
| When to sell | Half at +50%, the rest at +100%, all at −20%, or after 30 minutes |

Those numbers are placeholders to learn from, not a recommendation.

**Do the break-even maths.** Divide your average loss by your average loss plus your average win. With a −20% stop and a +50% target, you need to win about 29% of trades before costs. Take 5% off each trade for costs and you need about 36%.

**Count buyers, not just volume.** A few wallets trading with each other can fake volume. Faking many separate buyers is harder, though not impossible.

**Always set a maximum hold.** Many new tokens simply stop trading, and your money stops with them.

## How to paper trade on Pump.fun

Paper trading means running your rules on live prices with pretend money. Here is how to do it on Quants:

1. **Sign in with a Solana wallet.** You sign one message. No SOL moves and you do not need a balance.
2. **Describe your rules in plain English.** For example: "Buy new Pump.fun tokens when volume jumps. 0.05 SOL each. Stop at −20%. Get out after 30 minutes."
3. **Read the rules back.** The [assistant](https://quants.sh/features/ai-strategy-builder) writes them out and asks about anything you left open. Change whatever you disagree with.
4. **Backtest it.** [Replay the rules](https://quants.sh/features/backtesting) on recorded swaps. Free includes three backtests a month on the last 7 days of data.
5. **Run it on paper.** [Paper trading](https://quants.sh/features/paper-trading) is unlimited on every plan, and each trade shows the rule that caused it.
6. **Subtract real costs.** Paper fills leave out fees and slippage. Take at least the break-even figure from the table above off every trade, then judge the result.

Let it collect a useful number of trades. Ten tell you almost nothing.

## When should you go live?

Only when the strategy still looks worthwhile after you subtract costs **and** after you delete its three best trades. If the profit disappears with them, it was luck.

Then start as small as makes sense, set limits on open positions and orders per hour, and know where the stop button is. On Quants, live trading is separate from paper. It needs a funded live wallet, a risk notice you accept, and your press of the Deploy button.

## Scams to avoid

- **Anyone who asks for your seed phrase.** No trading bot needs the seed phrase of your main wallet.
- **Promised returns.** "2% a day" is a sales line, not a strategy.
- **Free bots from strangers.** Code that can sign transactions can also empty a wallet. Read it, or don't run it.
- **Bots that make fake volume.** They can break the law, and they cost you fees either way.

A stop loss will not save you from a rug pull, where the liquidity is removed and there is nobody left to sell to. The only real protection is a position small enough to lose.

## Quick questions

### Is there a free Pump.fun trading bot?

Yes. Quants has a free plan with unlimited paper trading and one live bot. Open-source bots are also free, but you run and secure them yourself. No bot removes the fees Pump.fun charges on each trade.

### Can you paper trade on Pump.fun?

We found no paper trading in Pump.fun's own documentation. You can use a tool that follows live Pump.fun prices with pretend money. Quants does this on every plan, including Free.

### Does Pump.fun allow bots?

Pump.fun runs on public Solana programs, and its fee page describes trades placed through third-party interfaces, so software can trade there. You are still responsible for following the law and each service's terms.

### Do Pump.fun bots guarantee profit?

No. Anyone who promises that is not being honest with you. A bot follows your rules, and the rules can lose all the money you give it.

### How much SOL do I need to start?

None to test on paper. If you go live later, use an amount you could lose completely, and remember that fixed network costs take a bigger share of very small trades.

## Sources

- [Pump.fun: fees (updated 4 December 2026)](https://pump.fun/docs/fees)
- [Pump.fun: the bonding curve](https://pump.fun/docs/bonding-curve)
- [CoinGecko: Pump.fun trader profits, April 2024 to April 2026](https://www.coingecko.com/research/publications/pump-fun-traders-are-making-a-comeback)
- [A developer's test of six Pump.fun bot versions](https://www.reddit.com/r/algotradingcrypto/comments/1y70i72/i_built_a_pumpfun_memecoin_bot_tested_6_versions/)

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
