# How to start live trading: the checklist

Web page: https://quants.sh/docs/going-live
Last updated: 2026-12-07

Live trading uses real money and you can lose all of it. Work through this list once, slowly, before your first live bot.

## Before you start

- The strategy has run on paper for long enough to judge.
- You subtracted costs and it still makes sense.
- You can name the amount you are ready to lose completely.
- You know where the Stop button is.

## Step by step

1. **Create a live wallet** in the app. Quants holds its keys. It is [not self-custody](https://quants.sh/security).
2. **Send a small amount of SOL** to it. Include a little extra for network fees.
3. **Lower the limits.** Start with one or two open positions and few orders per hour.
4. **Read the risk notice** and accept it only if you agree.
5. **Press Deploy** and choose live. From now on the bot trades without asking.
6. **Watch the first trade.** Compare the price you got with the price on paper. The difference is your real slippage.

## In the first week

- Check the bot once a day, not once a minute.
- Write down any wish to interfere. Do not act on it unless something is broken.
- Compare live results with the paper run. If live is much worse, stop and find out why.

## Stopping

**Stop** ends new orders, cancels unfilled ones and sells open positions. Selling takes a moment and can fill at a worse price. Check the wallet afterwards.

## Taking money out

Withdrawals go only to the wallet you sign in with, and you sign each one. Any [profit fee](https://quants.sh/fees) that is due is taken then.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
