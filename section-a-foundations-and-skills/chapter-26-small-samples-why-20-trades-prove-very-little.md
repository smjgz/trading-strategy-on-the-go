# Chapter 26 · Small samples: why 20 trades prove very little

The playbook reviews a setup after 20–30 trades. That is a sensible checkpoint, but it is not proof. Trading results are noisy, and a short run can make a good setup look broken or a bad one look brilliant.

## 26.1 The numbers

Take a setup that is genuinely profitable: it wins 40% of the time, winners pay 2R and losers cost 1R, so the expectancy is +0.2R per trade. A simulation of 200,000 runs shows how often it still looks like a loser:

| Trades taken | Chance the total is still negative | Win rate you might observe (90% of runs) |
|---|---|---|
| 20 | 25% | 20–60% |
| 50 | 16% | 28–52% |
| 100 | 9% | 32–48% |
| 200 | 2% | 34–46% |

Losing streaks are normal too. Over 100 trades of the same good setup, the longest losing streak is typically about 7: there is an 87% chance of at least 6 losses in a row, a 49% chance of 8, and a 21% chance of 10.

## 26.2 What to do with that

- **Judge process first.** In a small sample, 'did I follow the card?' tells you more than the P&L does.
- **Size for the streak.** At 1R = 20 USDC, ten losses in a row is 200 USDC. If that would change your behaviour, the size is too big.
- **Retire a setup on evidence, not on a bad week.** Twenty trades can flag a problem worth looking at; 100 or more are needed to be fairly sure.
- **The same humility applies to good runs.** Five wins in a row is not a new edge.
- **Small trades are mostly noise.** At small size, short-term results sit close to zero for a long time; for a long-term holder, how the main position is held through the cycle matters far more (Case 4 is one example).

## 26.3 The same picture, exactly

![Figure 26.1. The exact probability of each number of wins in 20 trades, for a coin flip (grey) and for a real 60% edge (blue). The two distributions overlap almost completely.](../images/ch24_binomial.png)

*Figure 26.1. The exact probability of each number of wins in 20 trades, for a coin flip (grey) and for a real 60% edge (blue). The two distributions overlap almost completely.*

Twenty trades cannot separate a coin flip from a good setup. With no edge at all (50% wins at 1:1), there is a 25% chance of 12 or more wins out of 20, a result that looks like a 60% edge. With a real 60% edge, there is also a 24% chance of 10 or fewer wins, a result that looks like no edge. A quarter of the time, the sample says the opposite of the truth.

## 26.4 How wide the uncertainty is

| Trades | Observed win rate 50%: the true rate is probably between | Width |
|---|---|---|
| 20 | 28% and 72% | ±22 points |
| 50 | 36% and 64% | ±14 points |
| 100 | 40% and 60% | ±10 points |
| 400 | 45% and 55% | ±5 points |

The ranges are 95% confidence intervals. To halve the uncertainty you need four times as many trades. A setup traded twice a week takes about four years to reach 400 trades, and the market's regime will have changed several times by then.

## 26.5 How many trades it takes

A rough rule: to be fairly confident an edge is real, you need about (2 × spread ÷ edge)² trades, where the edge is the expectancy per trade and the spread is how much single results vary, both in R. For the setup in 24.1 (40% winners at 2R), the edge is +0.2R and the spread about 1.5R, which gives about (2 × 1.5 ÷ 0.2)² ≈ 225 trades. That matches the simulation: after 200 trades only 2% of runs were still negative.

| Edge per trade | Spread of results | Trades needed (roughly) |
|---|---|---|
| +0.5R | 1.5R | about 35 |
| +0.3R | 1.5R | about 100 |
| +0.2R | 1.5R | about 225 |
| +0.1R | 1.5R | about 900 |

Small edges are real and valuable, but they are invisible in small samples. That is the strongest argument for judging process in the meantime.

## 26.6 The book's own small numbers

The sweep count in Chapter 21 found nine sweeps in ten level breaks. With ten events, the honest range for the true sweep rate is about 60% to 98%. The conclusion 'most breaks of a tested level in a range are sweeps' is well supported; '90%' is not. With 100 breaks and the same ratio, the range would narrow to about 83–94%.

| Observed | Sample | Likely true range |
|---|---|---|
| 9 sweeps in 10 | 10 | 60–98% |
| 18 in 20 | 20 | 70–97% |
| 90 in 100 | 100 | 83–94% |

## 26.7 Other ways samples mislead

- **One regime only.** Fifty trades taken in a range say nothing about the same setup in a trend (Chapter 12).
- **Selection.** Counting only the setups you remember, or only the coins that survived, flatters the result.
- **Overfitting.** Adjusting a rule until it fits the last thirty trades makes the past look better and the future worse. Each extra parameter needs more trades to justify it.
- **Changing the rules midway.** A card changed after trade 15 has two samples of 15, not one of 30.
- **Outliers.** One huge winner can carry a whole sample. Check the result without the best trade.

## 26.8 Working with small samples anyway

1. **Start sceptical.** Assume a new setup has no edge until the evidence is clearly against that.
1. **Pool similar trades** across coins and timeframes when the logic is the same, to grow the sample faster.
1. **Track process measures that converge faster:** rule adherence, average slippage, average MAE. They tell you within weeks whether the execution matches the plan.
1. **Use small size while the sample is small,** and raise it only as the count and the result both grow.

## 26.9 A quick check for your journal

Divide the average result per trade by its spread, then multiply by the square root of the number of trades. A value above about 2 suggests the edge is unlikely to be luck alone; below 1, the results are fully consistent with no edge.

| Journal | Trades | Average R | Spread of R | Check value | Reading |
|---|---|---|---|---|---|
| Card A | 30 | +0.25 | 1.4 | 0.25 ÷ 1.4 × √30 ≈ 1.0 | Consistent with luck; keep testing small |
| Card B | 80 | +0.30 | 1.5 | 0.30 ÷ 1.5 × √80 ≈ 1.8 | Promising; not yet conclusive |
| Card C | 150 | +0.25 | 1.3 | 0.25 ÷ 1.3 × √150 ≈ 2.4 | Likely a real edge in the regimes sampled |

The check is the standard t-statistic in plain words. It assumes trades are independent, which they are not quite (they share regimes), so treat it as a floor on scepticism, not as a proof.

> **In one line.** Expect long losing streaks even from a good setup, size so you can sit through them, and judge the process before the result.
