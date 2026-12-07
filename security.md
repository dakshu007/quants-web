# Quants security: wallets, keys and limits

> Trading bot security explained plainly: who holds the live wallet keys, how you sign in, where withdrawals go and what the AI assistant cannot do.

Web page: https://quants.sh/security
Last updated: 2026-12-07

| | Your wallet | Live wallet |
|---|---|---|
| Who holds the keys? | You do | The service does |
| What is it for? | Signing in and receiving withdrawals | Trading by your live bots |
| Can a bot trade from it? | No | Yes, by its rules |
| How does money leave? | Only when you sign in your wallet | Trades, fees, and withdrawals you sign |
| Where can withdrawals go? | Wherever you choose | Only to your wallet |

## Signing in

You sign one message with your Solana wallet. There is no password to steal, and the signature does not move funds. Session tokens are stored in hashed form.

## What the assistant cannot do

The AI assistant has no tool to deploy a strategy, place a trade, move funds or withdraw. Those actions belong to you.

## Stopping

You can stop one bot or all of them. Quants stops new orders, cancels the ones that have not filled and sells open positions. Check your wallet afterwards, because a sale can fail or fill late.

## What can still go wrong

Because the service holds live wallet keys, you are trusting it to protect them. No system is completely secure. Tokens can be fraudulent, liquidity can vanish and orders can fail. Keep only trading money in a live wallet.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
