# Chapter 24 · Position sizing and stops from structure

1. Find the **invalidation point** from structure.
1. Put the stop just beyond it, with a buffer of ~0.2–0.5 × ATR(1h). Never exactly on a round number or obvious level.
1. Only then size: **size = risk budget ÷ (entry − stop)**.

| Risk budget | Entry 1,420, stop 1,395 (25/ETH) |
|---|---|
| 50 USDC | 2.0 ETH |
| 62.5 USDC | 2.5 ETH |
| 100 USDC | 4.0 ETH |

- **Leverage is an output, not an input.** The binding limits are the risk budget and the liquidation guardrail (≥20% away). Use whichever size is smaller.
- The stop must sit far above liquidation.
- **R-multiples:** 1R = amount risked. Measure targets and results in R.
- **Expectancy** = win% × avg win − loss% × avg loss. A 40% win rate with 2R winners is +0.2R per trade; a 60% win rate with 0.5R winners loses money.
- Manage with structure: raise the stop under each new higher low; never widen it.
- Keep any long-term **core holding** (managed by liquidation distance) separate from **trading pieces** (managed by structural stops).

## 24.1 Fixed risk, variable size

![Figure 24.1. For a fixed amount at risk, the position size falls steeply as the stop moves away. Risking 200 USDC with a 1% stop allows 20,000 USDC of position; with a 5% stop, 4,000; with a 10% stop, 2,000.](../images/ch22_size.png)

*Figure 24.1. For a fixed amount at risk, the position size falls steeply as the stop moves away. Risking 200 USDC with a 1% stop allows 20,000 USDC of position; with a 5% stop, 4,000; with a 10% stop, 2,000.*

The order of decisions matters. Structure first sets the stop; the stop distance and the risk budget then set the size; leverage is whatever that size happens to need. Traders who start from leverage ('I'll use 10x') end up with stops placed where the leverage allows, not where the market says the idea is wrong.

## 24.2 Where invalidation sits, setup by setup

| Setup | The idea is wrong when… | Stop goes… |
|---|---|---|
| Breakout retest | Price closes back inside the zone it broke out of | Below the zone the breakout came from, plus a buffer (Chapter 21) |
| Range buy at support | The range low breaks on a close, not a wick | Beyond the whole sweep zone under the range low |
| Pullback in an uptrend | The last higher low breaks | Below that higher low, plus a buffer |
| Reclaim after a sweep | Price loses the reclaimed level again | Below the sweep low |
| Counter-trend bounce | The bounce fails at the first lower high and makes a new low | Below the low of the move |

## 24.3 The buffer: how far beyond the level

A stop exactly on the level is where everyone else's stop sits. Add a buffer based on how much the market normally overshoots. Two common measures:

- **ATR-based:** the average true range (ATR) is the average high-to-low range of recent candles, including gaps. On a 1-hour chart with an ATR of 15 points, a buffer of 0.3–0.5 × ATR is 5–8 points.
- **Sweep-based:** the larger overshoot of the last two or three sweeps of that kind of level (Chapter 21): about 1–1.5% for an intraday shelf, 3–4% for a tested daily low.

Use the larger of the two. A wider stop is not more risk if the size is reduced to match.

## 24.4 Worked example from account to order

| Step | Value | How |
|---|---|---|
| Account equity | 10,000 USDC |  |
| Risk per trade | 1% = 100 USDC | Chapter 25 |
| Entry | 1,500 | Limit at the retest |
| Invalidation | 1,470 | Bottom of the breakout zone |
| Buffer | 9 points (0.6%) | Larger of 0.5 × 1h ATR and recent overshoot |
| Stop | 1,461 | Invalidation minus buffer |
| Distance | 39 points | Entry − stop |
| Size | 2.56 ETH (about 3,850 USDC) | 100 ÷ 39 |
| Effective leverage | 0.38× | 3,850 ÷ 10,000: an output, not an input |
| Check fees and slippage | About 4 USDC | Round trip about 0.1% of notional: still well inside 1R |

## 24.5 Open risk across positions

- **Add up the risk of every open trade:** distance to stop × size. Keep the total, sometimes called portfolio heat, below about 3–5R.
- **Count correlated positions together.** Long ETH and long SOL with stops in the same sell-off are one risk, not two (Chapter 29).
- **A position with its stop at break-even carries no trade risk,** but it still carries gap and slippage risk.

## 24.6 Adding to a winner without adding risk

Move the stop on the first piece to break-even or better before adding. The second piece then carries the trade's only risk, sized as a new trade from its own stop. Done this way, a pyramid of three pieces never risks more than one.

## 24.7 Different coins, same risk

| Coin | Median daily range, 2025–2026 | Stop at 1.5 × daily range | Size for 100 USDC of risk |
|---|---|---|---|
| BTC | 3.0% | 4.5% | about 2,200 USDC |
| ETH | 4.5% | about 6.8% | about 1,500 USDC |
| SOL | 5.3% | about 8% | about 1,250 USDC |

The ranges are medians of the daily high-to-low range on Binance in 2025 and 2026; measure your own. The point is that the same 100 USDC of risk buys less of the more volatile coin, automatically.

## 24.8 Common sizing mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Size first, stop second | The stop lands wherever the budget allows, often inside the noise | Stop from structure, then size |
| Moving the stop to fit a bigger size | Same risk, worse placement | Take the smaller size |
| Ignoring fees on tight stops | A 0.3% stop with 0.1% costs loses a third of 1R to costs | Avoid stops tighter than about ten times the round-trip cost |
| Sizing on account balance, not equity | Unrealised losses are forgotten | Size from equity, including open P&L |
