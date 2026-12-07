# Trading bot prompts that give clear rules

Web page: https://quants.sh/docs/writing-prompts
Last updated: 2026-12-07

The assistant can only be as exact as you are. These patterns turn a feeling into something that can be tested.

## Replace feelings with numbers

| Instead of | Say |
|---|---|
| "Buy when it pumps" | "Buy when the price is up 15% in 10 minutes" |
| "Coins people like" | "At least 40 different buyers in 10 minutes" |
| "New coins" | "Tokens under 30 minutes old" |
| "Don't lose too much" | "Stop loss at −20%, 0.05 SOL a trade" |
| "Sell when it is done" | "Sell when price falls 15% from its top, or after one hour" |

## A template to copy

> Trade tokens on [venue] that are [age or other filter]. Buy when [condition 1] and [condition 2]. Use [amount] per trade, at most [number] open at once and [number] orders an hour. Sell [part] at [gain] and the rest at [gain]. Stop at [loss]. Sell after [time] at the latest.

## Ask questions, too

- "Which rule is most likely to stop this from trading?"
- "How many tokens match this right now?"
- "What would you remove to make it simpler?"
- "Explain the trailing stop with an example."

## The four commands

| Command | What it does |
|---|---|
| /explain | Reads the rules back in plain words |
| /tighten | Narrows the rules and saves a new version |
| /backtest | Replays the rules on recorded swaps |
| /deploy | Opens the paper deploy window. You still press the button |

## Change one thing at a time

If you change the entry, the stop and the size together, you will not know which one helped. Every change is saved as a new version, so you can always go back.

For ready-made prompts, open any page of the [strategy library](https://quants.sh/strategy-library) and press Copy.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
