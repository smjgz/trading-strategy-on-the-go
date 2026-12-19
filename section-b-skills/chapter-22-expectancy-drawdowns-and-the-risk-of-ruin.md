# Chapter 22 · Expectancy, drawdowns and the risk of ruin

Every strategy, however it is described, reduces to two questions: does it make money on average, and can you survive the bad runs long enough for the average to show? This chapter is the arithmetic behind both.

## 22.1 Expectancy in R

Measure every trade in R, the amount risked. Expectancy = win rate × average win − loss rate × average loss. The win rate needed to break even depends only on the reward-to-risk ratio: break-even win rate = 1 ÷ (1 + R).

| Average win (R) | Break-even win rate | At a 45% win rate |
|---|---|---|
| 1.0 | 50% | −0.10R per trade |
| 1.5 | 40% | +0.13R per trade |
| 2.0 | 33% | +0.35R per trade |
| 3.0 | 25% | +0.80R per trade |

Fees, funding and slippage come off every trade, so a small edge can vanish in costs. A strategy with +0.1R before costs and 0.1R of costs per trade is a hobby, not an edge.

## 22.2 Drawdown arithmetic

| Loss | Gain needed to recover |
|---|---|
| −10% | +11% |
| −25% | +33% |
| −50% | +100% |
| −75% | +300% |
| −90% | +900% |

Losses compound asymmetrically, which is why survival rules come first. A trader who loses 50% needs to double the remaining money just to get back to where they started.

## 22.3 Risk per trade and the risk of ruin

| Risk per trade | After 10 straight losses | After 20 straight losses |
|---|---|---|
| 1% | −9.6% | −18.2% |
| 2% | −18.3% | −33.2% |
| 5% | −40.1% | −64.2% |
| 10% | −65.1% | −87.8% |

Chapter 23 showed that a good setup with a 45% win rate still has a real chance of ten losses in a row over a year. At 1–2% per trade that streak is painful but survivable; at 10% it is close to the end of the account. Risk of ruin falls very fast as risk per trade falls, which is why professionals keep it small.

## 22.4 Sizing for volatility

- **The same risk budget means different sizes in different markets.** A coin that moves 6% a day needs half the position of one that moves 3%, for the same risk.
- **Use a volatility measure for the stop distance** (for example ATR, the average range of recent candles), and let size follow: size = risk budget ÷ stop distance.
- **When volatility jumps, size falls automatically.** That is the right reaction: wider swings, smaller pieces.

## 22.5 The Kelly idea, used carefully

The Kelly formula gives the fraction of capital that maximises long-run growth for a known edge. In trading the edge is never known precisely, and Kelly sizing produces brutal drawdowns even when it is right. Most practitioners use a quarter of Kelly or less. Its real lesson is qualitative: betting more than your edge justifies lowers long-run growth, even when each bet has a positive expectancy.

> **In one line.** A positive average is worthless if a normal bad run can end the account: keep risk per trade small enough to survive the streaks the maths says will come.
