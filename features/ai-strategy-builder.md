# An AI trading strategy builder that shows its work

Web page: https://quants.sh/features/ai-strategy-builder
Last updated: 2026-12-07

The Quants AI trading strategy builder turns a plain English description into a complete set of trading rules: which tokens, when to buy, how much, and when to sell. You can read, question and change every rule before anything runs.

1. Describe the idea: Write it the way you would tell a friend. Mention what to buy, how much and when to get out.
2. Answer what is missing: If you leave out the position size, stop loss or holding time, the assistant asks for it.
3. Read the rules back: You get a page with the tokens, entry, size and exits. Anything that cannot run is listed in plain words.
4. Change it safely: Each change saves a new version. You can restore an older one at any time.

## What can the assistant do?

It researches market data, drafts a strategy, explains each rule and suggests tighter ones. Four commands cover the common jobs.

- /explain reads the rules back in plain words
- /tighten narrows the rules and saves a new version
- /backtest replays them on recorded swaps, within your plan's limit
- /deploy opens the paper deploy window

## What can it not do?

The assistant cannot deploy a strategy, place a trade or move funds. It has no tool for any of those. The Deploy button is yours.

## Can I edit the rules myself?

Yes. The rules are structured data, so you can edit them directly, and the same checks run on your edits before they are saved.

## At a glance

- Input: Plain English, or edit the rules directly
- Entry window: 1 to 180 minutes
- Entry rules: Volume, swaps, buyers, net buying, price move, age, liquidity, indicators
- Versions: Every change is kept and can be restored
- AI credit: $1 to $25 a month, depending on plan (provisional)

## Limits

- Strategies buy first and sell later. Shorting is not supported.
- The assistant can misunderstand you. Read the rules before you deploy.
- Use beyond your plan's AI credit is paid as you go.

## Questions

### Is the AI picking trades for me?

No. The AI writes the rules with you. Once deployed, the bot follows those rules exactly. It does not improvise.

### What happens if my description is vague?

The assistant suggests values for what you left open and asks about essentials such as size, stop loss and holding time. Suggested values are yours to change.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
