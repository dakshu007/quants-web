# Pump.fun trading bot that follows your rules

Web page: https://quants.sh/pump-fun-trading-bot
Last updated: 2026-12-07

A Pump.fun trading bot watches new tokens and buys or sells when your conditions are met. With Quants you write those conditions in plain English, see them as rules, test them on paper at live Pump.fun prices and then decide whether to use real SOL.

## Example prompt

> On Pump.fun, buy tokens under 30 minutes old when at least 25 different wallets bought in the last 5 minutes and net buying is above 5 SOL. Use 0.05 SOL. Sell half at +60%, the rest at +150%. Stop at −25%. Get out after 40 minutes.

## At a glance

- Venues: Pump.fun bonding curve and PumpSwap
- Entry rules: Volume, swaps, buyers, net buying, age, price move, indicators
- Fastest rule window: 1 minute. It is not a sniper
- Paper trading: Unlimited, free, at live prices
- Venue fee: 1.25% each way on the curve, paid to Pump.fun's side, not to us

## What you can tell it

You do not need to learn a rule language. Say it, and the assistant writes it.

- **Which tokens:** Pump.fun, PumpSwap or both, and how old they may be.
- **When to buy:** dollars of volume, number of swaps, different buyers, net SOL bought, price up or down, or an indicator such as RSI.
- **How much:** a fixed amount in SOL or dollars, with a cap on open positions and orders per hour.
- **When to sell:** up to ten profit levels, a stop loss, a trailing stop, a time limit or an indicator.

## Why buyers matter more than volume

On a token that is ten minutes old, almost everything can be faked by one person with two wallets. A large number of separate buyers is harder to fake. It is not proof, but it is a better filter than volume alone.

## Start from a working example

Open one of these in the [strategy library](https://quants.sh/strategy-library) and change the numbers:

- [Fresh launch with real buyers](https://quants.sh/strategy-library/pump-fun-launch)
- [Graduation momentum on PumpSwap](https://quants.sh/strategy-library/pumpswap-graduation)
- [RSI dip buy](https://quants.sh/strategy-library/rsi-dip-buy)

## What it will not do

- It will not be first in a block.
- It will not copy another wallet.
- It will not make fake volume.
- It will not tell you that a token is safe.

For fees, scams and what the profit statistics really show, read [what Pump.fun bots cost](https://quants.sh/blog/pump-fun-fees).

## Questions

### Is this a Pump.fun sniper?

No. Snipers try to buy in the first block. Quants checks rules over at least one minute, so it buys after a token has shown some activity. You give up the very first price and skip many tokens that nobody else wanted.

### Does it keep working when a token graduates?

Yes. Your rules can cover both the Pump.fun bonding curve and PumpSwap, which is where a token trades after it graduates.

### How much does each trade cost?

Pump.fun lists 1.25% on the curve, so about 2.5% to get in and out. Slippage and network fees come on top. Quants takes 1% of net profit on winning trades and nothing on losing ones.

### Can it protect me from a rug pull?

No. A stop loss needs someone to sell to. If liquidity is removed, there may be nobody. Small positions and a limit on open trades are the real protection.

---

Trading digital assets is risky and you can lose all the money you trade with. Nothing on this site is financial advice. Backtests and paper trading do not predict live results. Token names, prices and trades shown on this site are invented examples, except where a tool says that its data is live or recorded.
