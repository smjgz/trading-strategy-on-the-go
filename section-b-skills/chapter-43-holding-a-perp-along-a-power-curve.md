# Chapter 43 · Holding a perp along a power curve

A fixed-size leveraged position gets more dangerous as price falls and more timid as it rises: exactly the wrong way round. Power-curve sizing makes the size a function of price instead, so the position shrinks on the way down and grows on the way up. This chapter covers the method, the maths, the return profile, what it costs, and how to run it in practice. The examples use a generic account: 10,000 USDC of equity with ETH at 1,450. Section C and Case 4 show one trader's version.

## 43.1 The idea

```
N(p) = N0 × (p ÷ p0)^k
```

N is the position size, p the price, N0 and p0 the starting size and price, and k the exponent that sets how strongly size follows price. k = 0 is a fixed position. k = 1 means size moves in proportion to price: half the price, half the ETH. k = 2 cuts and adds faster. In practice the curve is followed in steps (a staircase), with each step at a structure level rather than at every tick.

![Figure 43.1. Left: position size along the curve for k = 0, 1 and 2, all starting at 10.3 ETH (1.5× leverage at 1,450). Right: the resulting leverage. With k ≥ 1 leverage falls as price falls and tends toward k + 1 as price rises.](../images/powercurve_size.png)

*Figure 43.1. Left: position size along the curve for k = 0, 1 and 2, all starting at 10.3 ETH (1.5× leverage at 1,450). Right: the resulting leverage. With k ≥ 1 leverage falls as price falls and tends toward k + 1 as price rises.*

## 43.2 The maths in four results

1. **Equity has a floor.** Integrating the position over price gives equity E(p) = E0 + N0·p0 ÷ (k+1) × [(p/p0)^(k+1) − 1]. As price falls toward zero, equity approaches E0 × (1 − L0 ÷ (k+1)), where L0 is the starting leverage. With L0 = 1.5 and k = 1 the floor is 25% of the starting equity: 2,500 USDC.
1. **The survival condition is L0 < k + 1.** If the starting leverage is below k + 1, the floor is positive and a perfectly followed curve is never liquidated. If it is above, equity reaches zero at some price.
1. **Leverage tends toward k + 1 as price rises.** The curve becomes more aggressive in a bull market, but never beyond that limit; and it falls below the start as price falls.
1. **It generalises two familiar strategies.** Constant leverage (a leveraged ETF) is the special case L0 = k + 1 with a floor of zero. A floor plus a convex exposure above it is the same idea as portfolio insurance (CPPI) in traditional finance.

## 43.3 The return profile

![Figure 43.2. Equity against ETH price for three ways of holding the same 10,000 USDC: spot, a fixed 1.5× perp and a k = 1 power curve starting at 1.5×.](../images/powercurve_equity.png)

*Figure 43.2. Equity against ETH price for three ways of holding the same 10,000 USDC: spot, a fixed 1.5× perp and a k = 1 power curve starting at 1.5×.*

| ETH price | Spot (6.9 ETH) | Fixed perp 1.5× (10.3 ETH) | Power curve k = 1: size | Power curve: equity | Power curve: leverage |
|---|---|---|---|---|---|
| 725 (−50%) | 5,000 | 2,500 (3× leverage) | 5.2 ETH | 4,375 | 0.9× |
| 1,450 (start) | 10,000 | 10,000 | 10.3 ETH | 10,000 | 1.5× |
| 2,900 (2×) | 20,000 | 25,000 | 20.7 ETH | 32,500 | 1.9× |
| 4,350 (3×) | 30,000 | 40,000 | 31.0 ETH | 70,000 | 1.9× |

The curve loses less than the fixed perp on the way down, is never liquidated near 493 as the fixed perp is, and earns far more on the way up: equity grows roughly with the square of the price when k = 1. That convexity is the whole point of the method.

## 43.4 What it costs

- **Selling low and buying high.** Following the curve means selling into every fall and buying into every rise. In a range, that loses money on every round trip. For a continuously followed curve the drag is about ½ × k × notional × σ² per year: at 70% annual volatility and 15,000 USDC of notional, about 3,700 USDC a year in a pure range. Wider steps do not remove the cost; they only make it lumpier.
- **Funding** on the perp notional, which is highest in the euphoric rallies where the curve is largest (Chapter 31).
- **Gaps and slippage.** The maths assumes you can always trade at the curve. A cascade that jumps through several steps fills them lower, eating into the floor.
- **Discipline.** Each step down is a real sale at a loss, and each step up a purchase at a higher price. The plan fails if either is skipped.

## 43.5 How to run it

1. **Choose the floor and k.** Decide the equity you must keep in the worst case, then pick L0 and k so that E0 × (1 − L0 ÷ (k+1)) is at least that floor. k = 1 is a sensible default.
1. **Turn the curve into a staircase.** Compute the size at each structure level below and above price, and use those levels as steps. Steps at structure cost less than a uniform grid because fewer of them get swept (Chapter 21).
1. **Step down on closes, step up on confirmation.** Use the hysteresis of Chapter 30: reduce on a close below a step, add back on a reclaim, not on every wick.
1. **Use resting orders.** Sells resting at up-sweeps and bids resting at down-sweeps (Chapter 22) turn part of the range cost into income.
1. **Check the chain.** After every step, liquidation must stay below the next step with room to spare, and the deepest steps must still sit above the liquidation they protect.
1. **Cap the top.** Above a target, stop adding and take profit into strength: a large curve at the top of a cycle is exposed to the crash that ends it.
1. **Track the cost.** Log every step and the gap paid, so the real cost per cycle can be compared with the plan.

## 43.6 Pros and cons

| Pros | Cons |
|---|---|
| Survives deep falls by design when L0 < k + 1 | Loses in sideways markets through repeated sell-low, buy-high steps |
| Convex upside: gains grow faster than price in a trend | Funding is largest when the curve is largest |
| Leverage falls in bear markets instead of rising | Gaps can jump steps and eat into the floor |
| Rules are written in advance, so decisions are mechanical | Each step needs discipline; skipped steps break the maths |
| Works with any structure-based staircase | Underperforms a fixed position if price simply returns to where it started |

## 43.7 When it fits, and when it does not

- It fits a long-term holder with a strong thesis who expects a large trend over the cycle and accepts paying for the ranges on the way.
- It does not fit a market expected to range for years, an account that cannot afford the funding, or a trader who will not execute the step-downs.
- Spot holding is the simplest alternative: no floor needed, no funding, no curve to follow, and no convexity either.

## 43.8 Common mistakes when running a curve

| Mistake | What happens | Fix |
|---|---|---|
| Adding below the curve because price feels cheap | Size grows into a falling market; liquidation rises | Adds only at or above the planned step |
| Skipping a planned cut | The position is too big for the price; the next fall costs more | Cuts are orders, placed in advance |
| Steps too close together | Fees and whipsaw cost more than the curve earns | Steps at least one normal daily range apart |
| Ignoring funding | The rent erodes the margin the curve relies on | Include funding in the yearly cost estimate |
| Recomputing the curve after every move | The plan becomes a mood | Change the curve only at the monthly review |

> **In one line.** Let size follow price: shrink on the way down to protect a floor, grow on the way up to capture the trend, and treat the range cost as the known price of that convexity.
