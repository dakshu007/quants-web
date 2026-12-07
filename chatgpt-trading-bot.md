# ChatGPT trading bot: what works, and what does not

Web page: https://quants.sh/chatgpt-trading-bot
Last updated: 2026-12-07

ChatGPT and Claude are good at helping you think through a trading strategy. On their own they cannot watch the market all day or place trades. The practical way is to draft the idea with your AI, then run it as fixed rules in a tool such as Quants.

## Example prompt

> Paste your ChatGPT or Claude answer here and say: turn this into a strategy for Pump.fun and PumpSwap, ask me about anything missing, and list what you cannot run.

## At a glance

- Good at: Explaining, drafting, finding gaps in a plan
- Not good at: Live prices, steady attention, exact arithmetic
- With Quants: Paste the draft, get testable rules
- For developers: Data API and MCP access on the Max plan
- Who trades: The rules. Never the AI

## What each part should do

| Job | Chat AI | Rules bot |
|---|---|---|
| Come up with an idea | Good | No |
| Find holes in the idea | Good | No |
| Watch thousands of tokens | No | Good |
| Do the same thing every time | No | Good |
| Stop at −20% at 4 in the morning | No | Good |

## A prompt to copy

Paste this into ChatGPT, Claude or Gemini. Fill in the brackets.

> I want to test a trading strategy for new Solana tokens. My idea: [your idea]. Write it as rules with these parts: which tokens, when to buy with exact numbers, how much per trade, most positions open at once, profit targets, stop loss and maximum time. Then list three ways this could lose money, and what I should measure to find out. Do not predict prices and do not promise profit.

Then bring the answer to Quants. The [assistant](https://quants.sh/features/ai-strategy-builder) turns it into rules that can run and tells you plainly which parts cannot.

## Why not let the AI trade directly?

- **It can be tricked.** Token names are written by strangers. One could contain an instruction aimed at your AI.
- **It is not consistent.** Ask twice and you can get two decisions, so you cannot test it properly.
- **It is hard to review.** After a loss, "why did you buy?" gets you a story, not a reason.

Fixed rules have none of these problems. They can still be bad rules, which is why [testing](https://quants.sh/tools/backtest) comes next.

## For developers

If you want your own model to research the market, use the [Pump.fun API](https://quants.sh/pump-fun-api). It is read-only, so nothing your AI does there can place a trade.

## Questions

### Can ChatGPT trade crypto for me?

Not by itself. A normal chat has no wallet and does not run in the background. It can write code or a plan. Something else has to watch prices and send the trades.

### Can I use Claude as a trading bot?

The same applies. Claude is useful for writing and checking a strategy. If you connect it to market data, for example through MCP, it can also research. Keep it read-only and let fixed rules do the trading.

### Is it safe to let an AI agent trade directly?

It is risky. A model can misread an instruction or believe text hidden in a token's name. Quants avoids this by giving its assistant no tool to deploy, trade or move funds.

### Can I connect my own AI to Quants data?

Market data is available to AI tools through an MCP server, as part of the Max plan. It is read-only. See the Pump.fun API page for what it covers.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
