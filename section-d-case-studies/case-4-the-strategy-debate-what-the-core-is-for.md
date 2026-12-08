# Case 4 · The strategy debate: what the core is for

On the morning of 8 December, with the crash behind and a trip ahead, the trader and Claude stopped looking at charts and argued about the strategy itself. It started with a simple sum and ended with a different plan. This case keeps the debate in order, including the parts where Claude was wrong, because the corrections are the lesson.

## 4.1 The sum that started it

Tactical trades were sized at about 20 USDC per R. At roughly 40 trades a month and realistic win rates, the expected result was somewhere between −70 and +300 USDC a month, with a one-sigma swing of about ±190. The trader's reply was short: *then what's the point of the effort?*

The core looked no better on a one-year view. Over a year, the ETH perp plus SOL spot came out at roughly +160% in a bull market, about −5% sideways (funding alone ~250–300 USDC a month) and about −56% if ETH revisited 800. A hedged alternative (stake SOL, short SOL perp for funding) earned a few thousand a year in any market. The trader rejected all of these as small next to the loss already taken.

## 4.2 The fat tail

The trader's objection: the analysis was too conservative. In 2022–23, BTC fell to about 16k and nobody expected it to reach the 120ks; ETH went from about 800 to 4,900; SOL from about 8 to almost 300. Those tails belong in the calculation. Re-run over a full cycle (ETH back to 4,900, SOL near 290), the same portfolio came out around 340–360k, roughly six times its value. That reframed everything that followed.

```
The goal is not to trade for a potential −100 to 300 USDC loss or win. The goal is to keep current exposure and increase the exposure when the market is up. The cost of holding the perp is the forced sale on the low and the restock at a higher price.
```

## 4.3 What the insurance actually cost

If the 1,220 ladder stop sells 5 ETH, the old rule bought it back only when leverage after the purchase was back to 2.5×. With 20 ETH and no trim that point is near 1,595; after the trim it moves to about 1,870, because from 1,220 upwards only 15 ETH is earning. The round trip costs about 3,250 USDC per layer. Buying back in 1 ETH pieces (from about 1,520) lowers the average to about 1,690, but the real fix came later: stop waiting for a leverage ceiling at all.

## 4.4 The 1,285 cut, reviewed again

The trader called the 5 December disaster stop (7.5 ETH sold near 1,285, an hour before the 1,242.66 low) a bad move, and the review agreed. Three things were wrong with it: the stop sat inside the sweep zone under a low tested three times; it cut more than the immediate risk required (liquidation was then around 1,070); and it was sized to survive ETH at about 590, below the 2022 low, so every dollar of protection below 880 was paid for in ETH no longer held. By 8 December the cut had cost about 1,260 USDC of rebound; over a cycle to 4,900 it is about 27,000.

## 4.5 Buy-backs as risk and reward

The trader's next point: a buy-back is a trade with a risk and a reward, not only a question of liquidation. Buying back early, at higher leverage, makes each failed attempt cheap; the ladder still protects on the way down.

| Buy back 5 ETH at | Leverage after | Cost if 1,220 fires again | Gain at 2,000 |
|---|---|---|---|
| ~1,870 (2.5× rule) | 2.5× | 3,250 | 650 |
| ~1,570 (3×) | 3× | 1,750 | 2,150 |
| ~1,310 (4×) | 4× | 450 | 3,450 |
| ~1,250 (reclaim of 1,220) | ~4.4× | 150 | 3,750 |

The limit is not the leverage number but the distance from liquidation to the stops below. That became the liquidation guard in the plan.

## 4.6 Sizing as a power curve

The trader then described the shape he wanted: size up as the market goes up, size down as it falls, like a power curve, with the up-and-down cycles before the next bull market as the cost. Claude simulated it: size = N_0 × (price ÷ 1,453)^k on a grid, 120 random paths per scenario, about 67% annual volatility, real fees and funding.

![Figure D4.1. Median ending value of the ETH account plus a 10k reserve (start 19.9k) across five scenarios. The power curve beats a fixed size in every scenario except a long bear.](../images/debate_scenarios.png)

*Figure D4.1. Median ending value of the ETH account plus a 10k reserve (start 19.9k) across five scenarios. The power curve beats a fixed size in every scenario except a long bear.*

- **k sets where leverage settles on the way up:** leverage drifts toward k + 1. With k = 1 it falls toward 2× as price rises.
- **Survival needs starting leverage below k + 1** (before costs). At 3.0× with k = 1, the account was too thin without extra margin.
- **On a uniform grid, the cost of chop does not depend on the gap.** It is roughly ½ × k × notional × volatility² a year, the same 'time decay' an option buyer pays. A 1.5% or 8% gap gave the same result; only the number of round trips changed.
- **Bear then bull costs little:** scenario B (800, then 4,900) ended close to scenario C (straight up), because the curve buys back almost the same ETH at almost the same prices.
- **A large size at the top needs a taper:** with no profit-taking above ~3,000, a crash from 4,900 wiped out 98% of paths.

## 4.7 The correction: structure, not a grid

Claude's first answer leaned towards a cash reserve and a position that could never be liquidated. The trader rejected that as the same mistake as stopping a trade early: if the plan is a power curve with a fixed cost per cycle, retreating to spot or to a liquidation-proof size abandons the plan. He was right. A uniform grid is expensive only because ranges cross it again and again. Levels placed at daily structure, just outside the range, are touched only by a trend, so the cost really is the gaps paid.

What remains is one constraint, the equity budget: average size held on the way down × distance to the floor must stay inside equity, with every stop firing before liquidation. With 9.9k of equity and a floor at 880 (the 2022 low), the average size on the way down can be about 17 ETH; with a floor at 590 only about 11. That is why the 590 plan forced the 1,285 cut.

![Figure D4.2. The core as a staircase: size by price, with the gap (stop → re-entry) shaded for each layer. Below 1,453 the existing ladder; above, the planned re-entries.](../images/debate_staircase.png)

*Figure D4.2. The core as a staircase: size by price, with the gap (stop → re-entry) shaded for each layer. Below 1,453 the existing ladder; above, the planned re-entries.*

## 4.8 From two layers to three

The last refinement was about time frames. Short-term support, resistance and wicks are only the tools for timing; the direction comes from the bigger cycle trend. In a downtrend, find the right spot to de-risk; in an uptrend, find the right spot to add. The trader then named the full structure: (1) size up and down with the market at a fixed cost per cycle, (2) use the daily wave for stops and re-entries, (3) take intraday trades to stay close to the market and support the core build. That is now the plan in Section C.

## What changed

| Before 8 December | After |
|---|---|
| Goal implied by daily activity: earn from trades | Goal: keep and grow core exposure through the cycle; trades are a side layer |
| Buy back only when leverage ≤ 2.5× (1,595 / 1,870) | Re-enter each layer ~4% above its stop on a daily reclaim |
| Disaster stop under a tested low; floor at ~590 | Stops under daily swing lows; floor at the 2022 low (~880) |
| Leverage cap 1.3–1.5× (deferred) | Equity budget and a stop-before-liquidation check on every layer |
| Insurance cost unknown | Known cost per cycle: ~650 USDC now, ~2,300 at 40 ETH |

> **Is it a proper plan?** Yes, with three conditions: the levels must come from daily structure, not a grid; the equity budget is checked every time a layer is added; and funding is counted as part of the cost, because over a long sideways year it costs more than the gaps. Everything else is discipline.
