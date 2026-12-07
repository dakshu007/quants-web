# Quants quick start: your first paper strategy

Web page: https://quants.sh/docs/quick-start
Last updated: 2026-12-07

You need a Solana wallet and a few minutes. You do not need any SOL. At the end you will have a strategy running on paper.

## 1. Sign in

Open the app and connect a Solana wallet, such as Phantom or Solflare. The wallet asks you to sign one message. Signing proves that the wallet is yours. It does not move funds and does not give anyone access to them.

If the wallet asks you to approve a **transaction** at this point, stop and check the address of the page.

## 2. Describe a strategy

Write to the assistant the way you would explain it to a friend. Include four things:

- **Which tokens.** "New tokens on Pump.fun", or a token address.
- **When to buy.** "When volume jumps", "when RSI recovers from 30".
- **How much.** "0.05 SOL each, at most 5 at once".
- **When to sell.** "Half at +50%, stop at −20%, out after 30 minutes".

Anything you leave out, the assistant asks about.

## 3. Read the rules

The assistant returns a page with every rule written out. Read it once from top to bottom. If a sentence surprises you, change it now.

If something cannot run, the page says so and gives the reason.

## 4. Backtest it

Type **/backtest**. Quants replays the rules on recorded swaps and shows the result. Free includes three backtests a month on the last seven days.

## 5. Run it on paper

Press **Deploy** and choose paper. The strategy now checks live prices by itself. You can close the browser.

## 6. Come back later

Look at the trades after a day. Each one shows the rule that opened it and the rule that closed it. Take 3% to 5% off every trade for costs, because paper fills have none.

Next: [write better rules](https://quants.sh/docs/strategy-rules) or [read a backtest properly](https://quants.sh/docs/reading-a-backtest).

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
