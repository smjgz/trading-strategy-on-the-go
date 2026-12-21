# Chapter 23 · Expectancy, drawdowns and the risk of ruin

Every strategy, however it is described, reduces to two questions: does it make money on average, and can you survive the bad runs long enough for the average to show? This chapter is the arithmetic behind both.

## 23.1 Expectancy in R

Measure every trade in R, the amount risked. Expectancy = win rate × average win − loss rate × average loss. The win rate needed to break even depends only on the reward-to-risk ratio: break-even win rate = 1 ÷ (1 + R).

| Average win (R) | Break-even win rate | At a 45% win rate |
|---|---|---|
| 1.0 | 50% | −0.10R per trade |
| 1.5 | 40% | +0.13R per trade |
| 2.0 | 33% | +0.35R per trade |
| 3.0 | 25% | +0.80R per trade |

Fees, funding and slippage come off every trade, so a small edge can vanish in costs. A strategy with +0.1R before costs and 0.1R of costs per trade is a hobby, not an edge.

## 23.2 Drawdown arithmetic

| Loss | Gain needed to recover |
|---|---|
| −10% | +11% |
| −25% | +33% |
| −50% | +100% |
| −75% | +300% |
| −90% | +900% |

Losses compound asymmetrically, which is why survival rules come first. A trader who loses 50% needs to double the remaining money just to get back to where they started.

## 23.3 Risk per trade and the risk of ruin

| Risk per trade | After 10 straight losses | After 20 straight losses |
|---|---|---|
| 1% | −9.6% | −18.2% |
| 2% | −18.3% | −33.2% |
| 5% | −40.1% | −64.2% |
| 10% | −65.1% | −87.8% |

Chapter 24 showed that a good setup with a 45% win rate still has a real chance of ten losses in a row over a year. At 1–2% per trade that streak is painful but survivable; at 10% it is close to the end of the account. Risk of ruin falls very fast as risk per trade falls, which is why professionals keep it small.

## 23.4 Sizing for volatility

- **The same risk budget means different sizes in different markets.** A coin that moves 6% a day needs half the position of one that moves 3%, for the same risk.
- **Use a volatility measure for the stop distance** (for example ATR, the average range of recent candles), and let size follow: size = risk budget ÷ stop distance.
- **When volatility jumps, size falls automatically.** That is the right reaction: wider swings, smaller pieces.

## 23.5 The Kelly idea, used carefully

The Kelly formula gives the fraction of capital that maximises long-run growth for a known edge. In trading the edge is never known precisely, and Kelly sizing produces brutal drawdowns even when it is right. Most practitioners use a quarter of Kelly or less. Its real lesson is qualitative: betting more than your edge justifies lowers long-run growth, even when each bet has a positive expectancy.

## 23.6 What a real edge looks like over time

![Figure 23.1. Simulated: twenty accounts trading the same setup (45% winners paying 2R, 1% of equity risked per trade) for 200 trades. Every account ends higher, but the paths differ widely, and each one has flat or losing stretches of dozens of trades.](../images/ch23_equity.png)

*Figure 23.1. Simulated: twenty accounts trading the same setup (45% winners paying 2R, 1% of equity risked per trade) for 200 trades. Every account ends higher, but the paths differ widely, and each one has flat or losing stretches of dozens of trades.*

The simulation shows what expectancy feels like from the inside. The edge is +0.35R per trade, a good one, and still the typical account spends long periods going nowhere. The same setup, run with different risk per trade over 20,000 simulated accounts of 200 trades each, gives this:

| Risk per trade | Typical worst drawdown | Bad case (1 in 20) | Chance of a 50% drawdown |
|---|---|---|---|
| 1% | −9% | −15% | about 0% |
| 2% | −18% | −29% | about 0% |
| 5% | −40% | −59% | about 18% |
| 10% | −67% | −86% | about 94% |

At 10% risk the average account still ends far higher on paper, but almost every one of them first loses half its value. In practice few people keep following a system through that, and a real edge is never as certain as a simulated one. The Kelly fraction for this setup is 17.5% (win rate − loss rate ÷ payoff = 0.45 − 0.55 ÷ 2); a quarter of that is about 4%, and 1–2% leaves room for the edge being smaller than it looks.

## 23.7 Costs per trade, in R

|  | Gross | Fees and slippage | Funding | Net |
|---|---|---|---|---|
| Stop 1% away, held 1 day | +0.35R | about −0.10R | about −0.03R | +0.22R |
| Stop 0.4% away, held 1 day | +0.35R | about −0.25R | about −0.08R | +0.02R |
| Stop 5% away, held 2 weeks | +0.35R | about −0.02R | about −0.08R | +0.25R |

Costs are fixed in price terms, so they eat a bigger share of R when the stop is tight. The figures assume a round trip of about 0.1% of notional and funding of +0.01% per 8 hours; a tight-stop scalper pays the most for the same edge.

## 23.8 Other measures worth tracking

| Measure | Formula | Useful because |
|---|---|---|
| Profit factor | Gross profit ÷ gross loss | Above 1.3–1.5 after costs is a workable edge |
| Payoff ratio | Average win ÷ average loss | Shows whether the edge comes from size of wins or frequency |
| Maximum adverse excursion (MAE) | How far a trade went against you before the exit | If winners rarely go more than 0.5R against, stops may be too wide |
| Maximum favourable excursion (MFE) | How far a trade went in your favour before the exit | If losers often reached +1R first, the exits need work |
| Time in drawdown | Share of days below the previous equity high | Sets realistic expectations for patience |

## 23.9 Drawdown rules that decide in advance

| Drawdown from the equity high | Action |
|---|---|
| −5% | Normal. Check that the rules are being followed; no change |
| −10% | Halve risk per trade until a new equity high |
| −15% | Stop new trades for a week; review every trade since the high |
| −20% | Stop trading the setups involved until a review shows why |

The point is not that these exact numbers are right. It is that the decision is made when calm, so a drawdown triggers a procedure instead of a mood.

> **In one line.** A positive average is worthless if a normal bad run can end the account: keep risk per trade small enough to survive the streaks the maths says will come.
