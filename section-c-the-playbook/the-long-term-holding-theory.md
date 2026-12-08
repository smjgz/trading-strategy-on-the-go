# The long-term holding theory

Everything else in Section C serves this. It was finalised on 8 December 2026, after the debate in Case 4, and describes how to hold a leveraged core through a whole crypto cycle.

1. **The goal.** Keep the exposure and grow it while the market rises. The prize is the fat upside tail of a cycle, not monthly trading income.
1. **The price.** Holding leverage through a cycle has a known, fixed cost: the gap between each forced sale and its buy-back, plus funding. It is designed in, not a flaw.
1. **The staircase.** The core is held in layers, each with a stop below a structure level and a re-entry when price reclaims it. Size shrinks as the market falls and returns as it recovers: a power curve made by hand.
1. **Least-cost placement.** Gap cost per layer = size × (re-entry − stop), and most of the real cost comes from false triggers. Stops go beyond the sweep zone of major levels; re-entry on a close back above the level, buying the first retest.
1. **The equity budget is the only hard limit.** Average size on the way down × distance to the floor must fit inside equity, and every stop must fire at least 10% above liquidation at that moment. The floor is a real historical low.
1. **Maintain the margin actively.** Liquidation at least 20% away; the chain rechecked after every fill and every big move; funding drift watched. When a check fails, shrink into a bounce before the market forces it. A partial reduction you schedule is a premium; a liquidation is a penalty.
1. **Two time frames.** The cycle trend decides add, hold or de-risk; the daily wave decides the prices; intraday trades keep you close to the market and never touch the core.
1. **Rebuild in small pieces.** Past reductions are bought back 2.5 ETH at a time at support, each with a stop below the zone.
1. **Belief has a review, not a deadline.** Conviction sets direction; only the 'wrong if' list changes it (Chapters 19 and 21).
1. **Survive first.** An account still holding exposure when the cycle turns can buy back the upside; a liquidated one cannot.

## Placing the ladder at structure

Stops placed just beyond major levels are touched only by a real break, and leave more room above liquidation. Compared on the position of 8 December (20.5 ETH, ETH ~1,443):

| Ladder (5 ETH each) | Placed | Stop fires above liquidation by |
|---|---|---|
| 1,220 / 1,085 / 960 | Just under the cycle low and the FTX-era low; round numbers | 19% / 16% / 15% |
| 1,280 / 1,195 / 1,040 | Beyond the sweep zones of the 1,298 higher low, the 1,242 cycle low and the ~1,073 low of November 2022 | 23% / 25% / 29% |

## Preparing for a cascade

Do smaller stop steps help when the market cascades? A simulation of 20,000 cascades from the same position (depth −4% to −35%, random speed, each fired step bought back 3% above its stop after a V-reversal) says mostly not:

| 15 ETH of stops as | Avg gap cost (V-reversal) | 1-in-10 cost | Equity at the bottom (1-in-10) | Lowest buffer |
|---|---|---|---|---|
| 5 ETH × 3 (1,280 / 1,195 / 1,040) | $324 | $602 | $2,990 | 22.6% |
| 2.5 ETH × 6, split across each sweep zone | $332 | $603 | $3,070 | 23.2% |
| 1 ETH × 15, evenly 1,300–960 | $261 | $530 | $2,390 | 23.5% |

- **Cost follows how much ETH fires, not how it is sliced.** A cascade runs through every step above its bottom.
- **Splitting a layer across its sweep zone helps on shallow sweeps** (only half sells), not in cascades.
- **Order size is not the problem** at 2.5–5 ETH on a deep ETH book; slippage in a cascade comes from speed.
- **What prepares you:** a 20%+ liquidation buffer at every step; stop-market (not stop-limit) orders for deep layers, so a skipped fill never leaves you exposed near liquidation; and small **wick-catcher bids** resting beyond the likely sweep depth of a major level (for example ~1,205 under the 1,242 low), each with its own stop below the next level. In a V-reversal they buy back cheaper than the stops sold; in a real breakdown they lose a small, known amount.

> **Candidate design for the next review:** layers at 1,290 / 1,270, 1,215 / 1,195 and 1,055 / 1,035 (2.5 ETH each), one wick-catcher bid under the cycle low, and the 5.5 ETH core never stopped. Not a live change until reviewed.
