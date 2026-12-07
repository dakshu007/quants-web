# How live trading works on Quants

Web page: https://quants.sh/how-live-trading-works
Last updated: 2026-12-07

Live trading uses real money from a separate wallet. This page follows one trade from the moment you press Deploy until the money is back, and names who controls each step.

## The two wallets

You sign in with **your wallet**. Only you hold its keys, and no bot can trade from it.

Live bots trade from a **live wallet** that Quants creates for you. Quants holds its keys, because a bot has to sign a sale while you are asleep. This is custody, not self-custody. Put in trading money only.

## What has to happen before a bot can trade

1. You create a live wallet and send SOL to it.
2. You accept the risk notice.
3. You press Deploy and choose live.

The AI assistant cannot do any of these.

## What happens on one trade

| Step | Who acts | What can go wrong |
|---|---|---|
| A token matches your rules | The bot | The signal is already old when it is seen |
| Limits are checked | The bot | Too many open positions, so it waits |
| A swap is signed and sent | Quants, with the live wallet's keys | It fails because the price moved |
| The swap is filled | Solana and the venue | You get a worse price than expected |
| Exits are watched | The bot | The price jumps past your stop |
| The position is sold | The bot | There is too little liquidity to sell into |

## Where live trading is available

Live trading covers **Pump.fun** and **PumpSwap** by default. Other venues can be screened and, on Meteora, paper traded.

## What Stop does

Stop ends new orders at once. Orders that have not filled are cancelled. Then open positions are sold. If a sale fails, Quants tries again, so a stop can take a while to finish. Check the wallet when it says stopped.

## How you get your money back

You can withdraw only to the wallet you sign in with, and you approve each withdrawal with a signature. If a [profit fee](https://quants.sh/fees) is due, it is taken from the live wallet at that moment. It can also be taken earlier if it grows large compared with your balance or stays unpaid.

## If Quants is unavailable

While the service is down, your bot cannot open or close positions, and your exits are not watched. No online service is always available. This is one more reason to keep positions small.

## Questions

### Can Quants trade from the wallet I sign in with?

No. Signing in is one signed message. It gives no permission to move funds. Bots trade only from the separate live wallet.

### Can I export the live wallet's private key?

No. The service holds the keys of live wallets. To take your money elsewhere, withdraw it to the wallet you sign in with.

### Does a paper strategy ever turn live by itself?

No. Going live is a separate action with its own wallet, risk notice and Deploy button.

### How fast are live orders?

Rules are checked about every 20 seconds over a window of at least one minute. Quants is not built to be first in a block.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
