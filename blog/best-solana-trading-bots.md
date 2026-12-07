# 7 best Solana trading bots in 2026, compared from their own docs

Web page: https://quants.sh/blog/best-solana-trading-bots
Last updated: 2026-12-07

By the Quants team. Updated 2026-12-07.

**The short answer:** The best Solana trading bot depends on the job. Axiom suits active manual traders, Trojan and BONKbot suit Telegram users, GMGN suits copy trading, Maestro and Banana Gun suit sniping, and Quants suits people who want to write rules in plain English and test them first. Most charge about 1% on every buy and every sell.

Most "best bot" lists copy each other, and their fee numbers often disagree. For this one we read each product's own documentation on 7 December 2026 and linked it.

**Please know our interest:** we make Quants, which is one of the seven. We list its weak points next to everyone else's.

## The 7 best Solana trading bots at a glance

| Bot | Best for | Where it runs | Fee in its docs |
|---|---|---|---|
| Axiom | Active manual trading | Web | 0.95%, down to 0.75% with volume |
| Trojan | One account on web and Telegram | Web and Telegram | 1% per trade, with SOL cashback |
| BONKbot | Simple trading from Telegram | Telegram and web | 1% per swap, up to 25% cashback |
| GMGN | Copy trading | Web and Telegram | 1% per trade |
| Maestro | Sniping and signals | Telegram | 1% on every buy and sell |
| Banana Gun | Sniping, and trading through an AI assistant | Telegram and web | Not stated in the docs we read |
| Quants | Writing rules in plain English and testing them | Web | 1% of net profit per closed trade, plus plans from $0 |

We left out Photon and BullX because we could not confirm enough about them. What we did find is on [Quants vs Photon](https://quants.sh/compare/quants-vs-photon) and [Quants vs BullX](https://quants.sh/compare/quants-vs-bullx).

## What is a Solana trading bot?

A Solana trading bot is software that buys and sells tokens on Solana for you, following instructions you set. Three quite different products share the name:

- **Trading terminals** help you trade by hand, faster. You still make each decision.
- **Telegram bots** let you buy, sell and set simple exits from a chat.
- **Strategy bots** follow a full set of rules on their own, from what to buy to when to leave.

Pick the type first. A great sniping bot is a poor choice if what you want is to stop trading on impulse.

## 1. Axiom: best for active manual traders

Axiom is a web terminal with limit orders, wallet tracking, and orders that fire when a token migrates to its main pool.

- **Fees:** [its fee page](https://docs.axiom.trade/getting-started/fees/axiom-fees) lists a net fee of 0.95% at the first level, falling to 0.75% at the highest volume level, with cashback paid in SOL.
- **Keys:** [at sign-up](https://docs.axiom.trade/getting-started/signup) it shows you a recovery phrase, so you can restore the wallet elsewhere.
- **Watch out for:** it makes trading quicker, which is not the same as making it better. You still need a plan.

## 2. Trojan: best if you want web and Telegram together

Trojan runs as a web terminal and as a Telegram bot, and both share your wallets.

- **Fees:** 1% per successful trade, reduced by SOL cashback as your rank rises, according to [its FAQ](https://docs.trojan.com/faqs).
- **Automation:** limit orders with take profit and stop loss, repeated buys over time, auto-sell and copy trading.
- **Keys:** the docs describe the web terminal as non-custodial. The Telegram bot creates wallets and lets you export the private key.
- **Watch out for:** copy trading copies the losses too, and usually at a slightly worse price.

## 3. BONKbot: best for simple trading from Telegram

BONKbot is built for buying and selling in a few taps. It also has a web terminal called Telemetry.

- **Fees:** [1% on each successful swap](https://docs.bonkbot.io/fee-structure), with cashback of up to 25%.
- **Automation:** limit orders, a trailing stop and repeated buys. [Auto Strat](https://docs.bonkbot.io/telemetry/trading/auto-strat) saves up to three exit plans, each with up to four take profit and stop loss orders.
- **Keys:** stored in [secure computing hardware that the company says it cannot read](https://docs.bonkbot.io/bonkbot/features/private-key-encryption). Its own advice is to treat it as a hot wallet.
- **Watch out for:** the docs say it has no sniper for new pools.

## 4. GMGN: best for copy trading

GMGN combines token research with trading, with a focus on following profitable wallets.

- **Fees:** [1% per transaction](https://docs.gmgn.ai/index/gmgn-fees-settings), with network priority fees on top.
- **Automation:** limit orders, several take profit and stop loss presets, sniping, and [up to 10 copy trading tasks](https://docs.gmgn.ai/index/copy-trade-copy-smart-money-automatically-earn-sol) on Solana.
- **Keys:** [the docs say private keys cannot be exported](https://docs.gmgn.ai/index/tg-wallet-import-export-private-key-deposit-withdraw), including for wallets you import.
- **Watch out for:** a wallet that looks brilliant over a month may have had one lucky token.

## 5. Maestro: best for Telegram sniping

Maestro is one of the fuller Telegram bots, with sniping, signals and copy trading.

- **Fees:** [1% on every successful buy and sell](https://docs.maestro.trade/monetization).
- **Automation:** [take profit, stop loss and trailing stop](https://docs.maestro.trade/limit-orders/sell-limits), auto-sniping, and automatic buys from signals you choose.
- **Keys:** you can create or import a wallet, and export the key after entering a PIN.
- **Watch out for:** trade monitors expire, after 36 hours on the standard tier in the docs we read. Check what happens to your exits when they do.

## 6. Banana Gun: best for trading through an AI assistant

Banana Gun offers Telegram bots and a web app called Banana Pro, with limit orders, sniping and copy trading.

- **AI:** [its docs](https://docs.bananagun.io/) describe connecting an AI assistant to your account. You choose whether it can only look, or also trade.
- **Fees:** we could not find a token trading fee in the pages we read, so check it in the app.
- **Watch out for:** with trading allowed, the docs say the AI acts at once on a clear instruction. That is quick, and it leaves no pause to spot a mistake.

## 7. Quants: best for rules you can read and test

Quants is ours. You describe a strategy in plain English, an [AI assistant writes it as rules](https://quants.sh/features/ai-strategy-builder), and you can [backtest](https://quants.sh/features/backtesting) it and run it on [paper](https://quants.sh/features/paper-trading) before any money is involved. The AI cannot deploy, trade or move funds.

- **Fees:** [1% of net profit per closed trade](https://quants.sh/pricing), and nothing on a loss. Plans are Free, $15, $39 and $99 a month.
- **Automation:** volume, buyers, price moves, age, liquidity and technical indicators as entry rules, with profit targets, stop loss, trailing stop and maximum hold as exits.
- **Keys:** live bots trade from a separate wallet whose keys the service holds. It is [not self-custody](https://quants.sh/security). Withdrawals go only to the wallet you sign in with.
- **Watch out for:** it is not a sniper and has no copy trading. Live trading covers Pump.fun and PumpSwap by default, and backtest history only goes back to November 2026.

## Which Solana trading bot has the lowest fees?

Compare the whole round trip, not the headline. You pay the bot when you buy and again when you sell, and you pay the venue both times too.

Take a token on Pump.fun's bonding curve, where [the venue fee is 1.25%](https://pump.fun/docs/fees) each way:

| How the bot charges | Fees in and out | Price rise needed to break even |
|---|---|---|
| 1% per trade | 2.25% + 2.25% | 4.7% |
| 0.75% per trade | 2% + 2% | 4.1% |
| Only on profit | 1.25% + 1.25% | 2.5% |

These figures leave out network fees and slippage, which apply to all of them and can be larger than everything else on a thin token.

A profit-only fee is not automatically cheaper. A paid plan costs the same in a month when you barely trade, so add it to the sum.

## How to choose: five questions

1. **Do I want to decide, or do I want rules to decide?** Terminals for the first, strategy bots for the second.
2. **Who holds the keys?** Find the page that says so. If there isn't one, treat that as an answer.
3. **Can I test it without money?** If not, your first mistakes will be paid for.
4. **What does a losing trade cost me in fees?** Most bots charge the same on a loss as on a win.
5. **How do I stop it?** Find the stop button, and what happens to open positions, before you deposit.

## Our verdict

If you enjoy trading by hand, start with Axiom or Trojan. If you follow other wallets, look at GMGN. If you want to write down a plan, test it and let it run without your emotions, that is what we built Quants for.

Whichever you pick, use a separate wallet and start with an amount you can lose completely.

## Quick questions

### What is the best Solana trading bot for beginners?

One that lets you practise without money. Of the seven here, Quants is the only one where we found paper trading and backtesting in the documentation. It is our own product, so check that for yourself. If you want to trade by hand from your phone, BONKbot and Trojan are simple to start with.

### Which Solana trading bot has the lowest fees?

It depends on how you trade. Among bots that charge on every trade, Axiom lists the lowest published rate here, from 0.95% down to 0.75% with volume. Quants charges 1% of net profit instead of 1% of each trade, plus a monthly price on paid plans.

### Are Solana trading bots legal?

Using software to place your own trades is generally legal, but rules on crypto differ by country. Market manipulation, such as wash trading, is not allowed. Check the law where you live.

### Can a Solana trading bot steal my funds?

A bot that signs trades for you has some form of access to the wallet it trades from. Use a separate wallet, fund it with only what you can lose, and never give anyone the seed phrase of your main wallet.

### Do Solana trading bots make money?

A bot follows instructions faster and more consistently than a person. It does not make a bad strategy good. Fees, slippage and failed trades can turn a small edge into a loss.

## Sources

- [Axiom: fees](https://docs.axiom.trade/getting-started/fees/axiom-fees)
- [Axiom: sign-up and recovery phrase](https://docs.axiom.trade/getting-started/signup)
- [Trojan: FAQ](https://docs.trojan.com/faqs)
- [BONKbot: fee structure](https://docs.bonkbot.io/fee-structure)
- [BONKbot: Auto Strat](https://docs.bonkbot.io/telemetry/trading/auto-strat)
- [BONKbot: private key storage](https://docs.bonkbot.io/bonkbot/features/private-key-encryption)
- [GMGN: fees and settings](https://docs.gmgn.ai/index/gmgn-fees-settings)
- [GMGN: copy trade](https://docs.gmgn.ai/index/copy-trade-copy-smart-money-automatically-earn-sol)
- [GMGN: wallets and private keys](https://docs.gmgn.ai/index/tg-wallet-import-export-private-key-deposit-withdraw)
- [Maestro: fees](https://docs.maestro.trade/monetization)
- [Maestro: sell limits](https://docs.maestro.trade/limit-orders/sell-limits)
- [Banana Gun: documentation](https://docs.bananagun.io/)
- [Pump.fun: fees](https://pump.fun/docs/fees)

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
