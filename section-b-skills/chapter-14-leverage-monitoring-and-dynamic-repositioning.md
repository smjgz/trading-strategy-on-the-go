# Chapter 14 · Leverage monitoring and dynamic repositioning

A long position financed partly with borrowed money (a perp, or spot used as perp collateral) does not keep its leverage. If nothing is done, leverage rises as price falls, slowly at first and then very fast. This lesson turns the problem into a monitoring rule.

## One number explains everything: debt per ETH

```
d = (total ETH × price − equity) ÷ total ETH        L(p) = p ÷ (p − d)        liq ≈ d ÷ (1 − mm)
```

d is the price at which equity would reach zero; it barely moves unless you trade or add or withdraw margin. Leverage depends only on how far price is above d.

| ETH price | Leverage if 1.3× at 5,000 (d ≈ 1,154) |
|---|---|
| 5,000 | 1.30× |
| 3,500 | 1.49× |
| 2,500 | 1.86× |
| 2,000 | 2.36× |
| 1,600 | 3.59× |
| 1,400 | 5.69× |
| ~1,180 | liquidation |

![Figure 14.1. Red: leverage drift from 1.3× at 5,000 with no action. Green: the band rule, rebalancing back to 1.3× whenever leverage exceeds 1.5× (triggers near 3,460, 2,390 and 1,650).](../images/leverage_drift.png)

*Figure 14.1. Red: leverage drift from 1.3× at 5,000 with no action. Green: the band rule, rebalancing back to 1.3× whenever leverage exceeds 1.5× (triggers near 3,460, 2,390 and 1,650).*

## The band rule

1. **Choose a target and a cap** (e.g. target 1.3×, cap 1.5×).
1. **Pre-compute the trigger price** where leverage hits the cap: p_cap = d × cap ÷ (cap − 1). Set a price alert there.
1. **When leverage is above the cap, return to target**, by selling ETH exposure (q = total ETH − target × equity ÷ price) or adding USDC (target-notional − equity). Mandatory.
1. **When price rises and leverage falls below target,** re-levering is optional, and only on higher-timeframe confirmation. Never forced.
1. **Check on a schedule:** monthly, after every −20% move, and before weekends or known events.

## Why a band and not constant leverage

- Constant rebalancing sells every dip and buys every rise, which bleeds money in ranges (volatility decay).
- A band acts only on meaningful drift, so a handful of decisions per cycle, at prices you know in advance.
- The rule is asymmetric on purpose: de-levering on the way down is mandatory; re-levering on the way up is optional.

## Repositioning when you are already far above the cap

Applying the full rule at a crash low means selling a large amount at the worst price. Use a glide path instead: first restore survival (liquidation ≥20% away and below sweep zones), then step leverage down toward the cap with new cash, on strong bounces, and at structural resistance, re-checking each step.

> **Tool:** the journal's *Leverage monitor* sheet takes price, total ETH exposure and equity, and returns current leverage, d, estimated liquidation, the cap trigger price, the ETH to sell or USDC to add, and a price ladder. **Case:** 1.3× at ~5,000 became the liquidation problem of 4–5 Dec at ~1,500 with no trade at all (Section D).

## The control system: trim on breaks, add on confirmation

Everything above can be compressed into one control loop for any leveraged long that you intend to hold: **trim when structure breaks, add when the trend confirms, never add above the leverage ceiling, and keep every stop well above the liquidation it protects.** It is the most important risk lesson in this book, because it is what decides whether a position survives long enough for the thesis to play out.

> **Why it matters.** Without a loop, leverage drifts the wrong way on its own: it rises as price falls (the position gets riskier exactly when the market is weakest) and falls as price rises (the position gets more timid exactly when the trend is paying). The loop pushes back against both drifts.

## Three numbers, three different jobs

| Number | Job | Example value | What it answers |
|---|---|---|---|
| Leverage ceiling | Gate for adding | 2.5× (liquidation ~39% below price) | May I add now? |
| Stop buffer | Placement of stops | Each stop ≥20% above the liquidation it protects | Where do the stops go? |
| Long-term target | Destination | 1.3–1.5×, or spot | Where should the position end up? |

Mixing them up is a common error: "keep leverage under 20%" mixes a buffer with a ratio. Effective leverage is a ratio (notional ÷ equity), and the distance to liquidation is roughly its inverse: about 1 ÷ L, minus the maintenance margin. So 2× ≈ 49% away, 2.5× ≈ 39%, 3.5× ≈ 27%, 5× ≈ 18%.

![Figure 14.2. Leverage of an example 20 ETH position (debt per ETH ≈ 957) as a function of price, with no trades. Above the 2.5× ceiling only trims are allowed; in the band, adds are allowed after confirmation and only back up to the ceiling. Right axis: approximate drop to liquidation.](../images/risk_three_numbers.png)

*Figure 14.2. Leverage of an example 20 ETH position (debt per ETH ≈ 957) as a function of price, with no trades. Above the 2.5× ceiling only trims are allowed; in the band, adds are allowed after confirmation and only back up to the ceiling. Right axis: approximate drop to liquidation.*

## The loop, step by step

| State | Trigger | Action | Why |
|---|---|---|---|
| Leverage above ceiling, trend down | Structure break: a 1h close below support, a lower high, a stop level hit | Trim (reduce-only), mostly permanent | Restores the buffer while price is still above the danger zone |
| Any state, no new signal | Price chops between the last break and the next confirmation | Do nothing | This is the hysteresis gap: it stops you trading every swing |
| Leverage falling with price rising | No confirmation yet | Hold; let price do the de-levering | A rising price lowers leverage without any trade |
| Leverage at or below ceiling, trend up | Confirmation: acceptance above the last lower high, held retest, BTC agrees | Add only back up to the ceiling | Size grows with profits, never with hope |
| After any add or new higher low | New structure | Raise the stop ladder under the new low | Protection follows the profit |

![Figure 14.3. Schematic only, not a forecast. Top: a trim fires when the low breaks; nothing happens inside the shaded gap; confirmation above the last lower high is noted, but adds wait until leverage is below 2.5×, then each add brings it back to the ceiling. Bottom: leverage (purple) and ETH held (grey ÷ 10).](../images/risk_hysteresis.png)

*Figure 14.3. Schematic only, not a forecast. Top: a trim fires when the low breaks; nothing happens inside the shaded gap; confirmation above the last lower high is noted, but adds wait until leverage is below 2.5×, then each add brings it back to the ceiling. Bottom: leverage (purple) and ETH held (grey ÷ 10).*

## Why the triggers are asymmetric

- **Selling needs less proof than buying.** A break threatens survival; a missed rally only costs opportunity. So trims fire on a break; adds wait for confirmation.
- **The gap between them is the point.** If the trim and add levels were the same, every wick would sell you out and every bounce would buy you back: selling low and buying high on repeat. The distance between a break level and a confirmation level is the hysteresis that prevents churn.
- **Trims are mostly permanent.** Buying back is a separate decision with its own signal (sweep and reclaim, or a confirmed trend), not an automatic reversal.
- **Adds are capped by leverage, not by conviction.** Feeling sure is not a reason to exceed the ceiling.

## The stop ladder: the loop's automatic half

Trims on breaks can be pre-placed as reduce-only stop-market orders. Three rules shape the ladder: each trigger sits at least ~20% above the liquidation it protects, even after ~2% slippage (trigger ≥ liq ÷ 0.8); triggers go below structure and round numbers so ordinary sweeps don't fire them; steps are few and wide, because each fill is a permanent sale. Total stop size = position minus the core you never want stopped.

![Figure 14.4. An example ladder for 20 ETH: three 5 ETH stops (1,220 / 1,085 / 960) and a 5 ETH unstopped core. Each layer moves liquidation down before price can reach it.](../images/risk_stop_ladder.png)

*Figure 14.4. An example ladder for 20 ETH: three 5 ETH stops (1,220 / 1,085 / 960) and a 5 ETH unstopped core. Each layer moves liquidation down before price can reach it.*

## Worked example: 20 ETH at 1,343 with no spare cash

| Situation | Leverage | Liquidation | Allowed |
|---|---|---|---|
| 20 ETH at 1,343, zero cash | 3.5× | 976 (27% away) | Hold; trim on breaks; no adds |
| If the 1,243 low breaks (stop 1,220 fills) | → ~3.5× at 1,220 | ~887 | Next layer pre-placed at 1,085 |
| Price rises to ~1,595 with no trades | 2.5× | 977 (39% away) | Ceiling reached; adds now possible after confirmation |
| Confirmed trend at 1,700 / 1,800 / 2,000 | back to 2.5× each time | ~1,041 / ~1,102 / ~1,224 | Add ~2 / ~3.4 / ~6 ETH |

## Common mistakes

- Adding into a falling market to "average down" with no cash: raises debt and liquidation at the worst time.
- Moving a disaster stop up to just under a fresh minor low: turns insurance into a trading stop that fires on noise.
- Re-buying immediately after a trim because price bounced: no confirmation, so it undoes the trim.
- Letting a stop ladder exceed the position after a manual trim: the stops could sell the core. Resize the ladder whenever size changes.
- Ignoring funding and fees: they leak from margin and slowly raise the liquidation price.

> **Checklist before any change.** 1) What is effective leverage now, and is it above the ceiling? 2) Is there a structure break (trim) or a confirmation (add), or neither (do nothing)? 3) After the change, is liquidation still ≥20% below every stop, and below the nearest sweep zone? 4) Does the stop ladder still total position minus core? 5) Is the change written in the journal?
