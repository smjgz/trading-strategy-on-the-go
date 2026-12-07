# Chapter 7 · Position sizing and stops from structure

1. Find the **invalidation point** from structure.
1. Put the stop just beyond it, with a buffer of ~0.2–0.5 × ATR(1h). Never exactly on a round number or obvious level.
1. Only then size: **size = risk budget ÷ (entry − stop)**.

| Risk budget | Entry 1,420, stop 1,395 (25/ETH) |
|---|---|
| 50 USDC | 2.0 ETH |
| 62.5 USDC | 2.5 ETH (the plan) |
| 100 USDC | 4.0 ETH |

- **Leverage is an output, not an input.** The binding limits are the risk budget and the liquidation guardrail (≥20% away). Use whichever size is smaller.
- The stop must sit far above liquidation.
- **R-multiples:** 1R = amount risked. Measure targets and results in R.
- **Expectancy** = win% × avg win − loss% × avg loss. A 40% win rate with 2R winners is +0.2R per trade; a 60% win rate with 0.5R winners loses money.
- Manage with structure: raise the stop under each new higher low; never widen it.
- Keep the **core position** (managed by liquidation distance) separate from **trading pieces** (managed by structural stops).
