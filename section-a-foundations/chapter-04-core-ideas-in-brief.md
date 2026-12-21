# Chapter 4 · Core ideas in brief

This chapter gathers, in compact form, the ideas the rest of the book keeps returning to: price levels, sweeps, the shape of returns, market regimes, entries, leverage and positioning. Each one is developed fully in a later chapter; here the goal is a working vocabulary.

## 4.1 Support and resistance are zones, not lines

A level is a price area where many orders sit: limit orders, stops and liquidations. Treat it as a zone roughly the size of normal noise, and cluster nearby swing points into one zone instead of drawing many thin lines.

- **Why levels work:** traders remember prices where they bought, sold or got hurt, and place orders there again. Crowding makes a level self-reinforcing until the orders run out.
- **Role flip:** broken support often becomes resistance. Buyers trapped below want to exit at breakeven, and breakdown shorts defend their entry.
- **Bigger timeframe, bigger level:** a weekly cycle low outranks a 1h swing high.

## 4.2 Sweeps, needles and reclaims

A **sweep** (stop hunt, liquidity grab) is a fast poke through an obvious level that triggers the stops and liquidations clustered beyond it, followed by a snap back. Large players need that forced flow to fill size.

| Level type | Typical sweep depth |
|---|---|
| Minor intraday level | ~0.1–0.3 × ATR (1h) |
| Range edge | ~0.3–0.7 × ATR (1h/4h) |
| Yearly low / round number | ~0.5–1.5 × ATR (4h/1d) |

- **Sweep vs break:** a sweep closes back inside the level; a break closes beyond it and holds.
- **Needle and reclaim:** after a deep wick, wait for a close back above the level (reclaim confirmed). No reclaim within a few candles means the level is in doubt.
- **Liquidation placement:** keep your liquidation price below the likely sweep zone, never inside it.

![Figure 4.1. Sweep, break, and break with retest. The verdict comes from where the candle closes relative to the level.](../images/sweep_vs_break.png)

*Figure 4.1. Sweep, break, and break with retest. The verdict comes from where the candle closes relative to the level.*

## 4.3 Why price zig-zags: distributions

- Returns are **fat-tailed**, not normal: big moves happen far more often than a bell curve predicts.
- **Volatility clusters:** calm periods and wild periods come in streaks.
- Order sizes follow a **power law**: many small orders, a few huge ones. Order flow is self-exciting (one burst triggers the next), which is why cascades happen.
- Up-down-up-down motion comes from many traders with different horizons and from liquidity being consumed and replenished, not from a single 'true value'.

## 4.4 Regimes: trend, range, capitulation

The same strategy wins in one regime and bleeds in another. Read the regime from the higher timeframe (4h/daily) and time entries on the lower one (1h/15m).

- **Trend:** buy pullbacks / sell rallies with the trend; breakouts follow through.
- **Range:** fade the edges, avoid the middle; breakouts often fail (whipsaw).
- **Capitulation:** volume spikes, forced selling, fast reversal once it exhausts.
- **Unclear regime = no trade.** Whipsaw is the cost of trading a range as if it were a trend.

## 4.5 Entries and risk/reward

| Entry type | Pros | Cons |
|---|---|---|
| Anticipation (at the level) | Best price, tight stop | No confirmation, more failures |
| Breakout (close beyond) | Confirmed | Worse price, fake-outs |
| Retest (break, then hold) | Confirmed + decent price | Sometimes never comes |

- The middle of a range is the worst risk/reward: far from both invalidation and target.
- Buy where you can be wrong cheaply, or where you have been proven right.
- 'Buy high, sell low' feels wrong but is often correct: you pay up for confirmation and cut size when your thesis breaks.

## 4.6 Leverage and liquidation

Approximate liquidation price for a long perp with maintenance margin mm (~2%):

```
liq ≈ (N·p − E) / (N·(1 − mm))        effective leverage(p) ≈ p / (p − liq·(1 − mm))
```

- Effective leverage **rises as price falls**: the same position gets riskier on the way down.
- Selling perp near the lows moves liquidation only a little; adding margin moves it a lot.
- Constant-leverage rebalancing means buying after rises and selling after falls (volatility decay). Use a ceiling on leverage rather than a fixed target.

## 4.7 Open interest, funding and cross-asset context

| Price | OI | Meaning |
|---|---|---|
| ↑ | ↑ | New longs: real demand |
| ↑ | ↓ | Short covering: sharp, often short-lived |
| ↓ | ↑ | New shorts: real selling |
| ↓ | ↓ | Longs liquidated: forced selling that exhausts itself |

- Funding shows the crowded side; the crowd is fuel for the opposite move.
- BTC is the gate for alts: an ETH long setup is weaker while BTC is breaking down.
- Relative strength (ETH/BTC, ETH/SOL) shows which coin leads a move.

## 4.8 Twelve terms used throughout the book

| Term | Meaning |
|---|---|
| Notional | The full value of a position: size × price |
| Equity | Account value including unrealised profit and loss |
| Effective leverage | Notional ÷ equity; rises as price falls on a long |
| Liquidation price | The price at which the venue closes the position because equity has run out |
| Buffer | Distance from price to liquidation, in percent |
| 1R | The amount risked on a trade, from entry to stop |
| Sweep | A move through a level that closes back inside it |
| Close | The final price of a candle; the book decides on closes, not touches |
| Reduce-only | An order flag that can shrink a position but never open or grow one |
| Funding | The periodic payment between longs and shorts on a perp |
| Regime | Trend, range, capitulation or crash: the market's current mode (Chapter 10) |
| Power curve | Holding more as price rises and less as it falls, along a planned path (Chapter 43) |

## 4.9 The ideas together, on one chart

ETH in December 2026 uses almost every idea in this chapter. After a two-month downtrend (lower highs and lower lows), ETH capitulated on 5 December: the heaviest volume of the quarter, a long lower wick to 1,243 and funding turning negative. The regime moved from trend to capitulation, then range. Inside the range, levels behaved as zones: lows near 1,400 and 1,300 were swept and reclaimed several times, highs near 1,520 likewise. On 19 December a close above the range top was a breakout; whether it holds depends on the retest, and on BTC, which failed back below its own breakout level two days later.

| Idea | Where it showed |
|---|---|
| Zones, not lines | 1,400–1,425 and 1,300–1,310 held as areas, with wicks through them |
| Sweeps and reclaims | Repeated pokes under the lows, closed back inside within hours |
| Fat tails | A 13% day for BTC on 4 December, many times a normal day |
| Regimes | Downtrend → capitulation → range → attempted breakout |
| Entries | Bids resting in the sweep zones filled at better prices than buying the reclaim |
| Leverage | A falling price raised effective leverage on every long without any new trade |
| Cross-asset | ETH's breakout lost support when BTC closed back below 46,483 |
