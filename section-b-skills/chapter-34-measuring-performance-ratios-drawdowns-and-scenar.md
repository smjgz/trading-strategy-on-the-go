# Chapter 34 · Measuring performance: ratios, drawdowns and scenario analysis

A return figure on its own says almost nothing. Fifty per cent in a year is excellent if the worst moment was a 10% dip and alarming if it came with a 70% fall on the way. This chapter explains the measures used to judge a strategy, a portfolio or a trader: risk-adjusted ratios, drawdowns and their anatomy, tail measures, and the scenario and disaster analysis that asks what happens when the measures stop applying. All numbers are from Binance daily closes from January 2021 to 18 December 2026 unless marked as illustrative. Chapter 25 introduced VaR and stress tests; this chapter goes further on both.

## 34.1 Return first, measured properly

| Measure | How it is calculated | Watch out for |
|---|---|---|
| Total return | End value ÷ start value − 1 | Says nothing about time or risk |
| Compound annual growth rate (CAGR) | (End ÷ start)^(1 ÷ years) − 1 | Very sensitive to the start and end dates |
| Arithmetic average return | Mean of the period returns | Overstates growth when returns swing: +50% then −50% averages 0% but loses 25% |
| Time-weighted return | Chains period returns, ignoring deposits and withdrawals | The right measure of a strategy's skill |
| Money-weighted return (IRR) | Return including the timing of deposits | The right measure of what the investor actually earned |

The gap between the arithmetic and the compound return is called volatility drag, roughly half the variance a year. At ETH's volatility of 77% a year, the drag is about 0.77² ÷ 2 ≈ 30% a year: an asset with an average daily return that looks generous can still compound slowly. Leverage multiplies the drag by the square of the leverage, which is why a 2× position held through volatile years can lose money even when the asset ends higher.

## 34.2 Risk-adjusted ratios

| Ratio | Formula | What it rewards | Weakness |
|---|---|---|---|
| Sharpe | (Return − risk-free rate) ÷ volatility | Return per unit of total variability | Punishes upside swings as much as downside; assumes a bell curve |
| Sortino | (Return − target) ÷ downside deviation | Return per unit of harmful variability | Needs many down periods to estimate |
| Calmar (or MAR) | CAGR ÷ maximum drawdown | Return per unit of the worst pain | Rests on one event, the single worst drawdown |
| Ulcer performance index | Excess return ÷ Ulcer index | Return per unit of depth and length of drawdowns | Less familiar; depends on the window |
| Information ratio | Return above a benchmark ÷ tracking error | Skill against a benchmark such as buy and hold | Only as good as the benchmark chosen |
| Omega and gain-to-pain | Sum of gains ÷ sum of losses | Uses the whole distribution | Less comparable across sources |

All ratios here use daily returns scaled to a year with 365 days, because crypto trades every day; stock data uses 252. A risk-free rate of zero is assumed, which flatters nothing much when the ratios are this low but matters for a strategy that sits in cash earning interest.

| 2021–2026 | BTC | ETH | SOL | ETH 50-day trend rule (Ch 33) |
|---|---|---|---|---|
| Yearly return (CAGR) | 7.7% | 13.1% | 78.2% | 24.4% |
| Volatility | 57% | 77% | 108% | 49% |
| Sharpe ratio | 0.42 | 0.54 | 1.07 | 0.69 |
| Sortino ratio | 0.61 | 0.80 | 1.69 | 1.04 |
| Maximum drawdown | −77% | −79% | −96% | −55% |
| Calmar ratio | 0.10 | 0.17 | 0.81 | 0.45 |
| Ulcer index | 41% | 49% | 61% | 31% |
| Longest time below a previous high | 847 days | 1,383 days | 1,169 days | 842 days |
| Share of days more than 20% below the high | 66% | 85% | 86% | 69% |

Two warnings about this table. SOL's numbers start in January 2021 at under 2 USD, so its yearly return is mostly one early run; starting a year later would give a very different picture. And the trend rule's Sortino looks good partly because it was out of the market more than half the time, so it had few down days to count. Ratios compare well only when the periods, the data and the costs are the same.

## 34.3 How much a Sharpe ratio can be trusted

![Figure 34.1. Sharpe ratio over the previous 365 days. Each coin spent long stretches above +1 and below −1; a one-year Sharpe ratio is mostly a description of the regime.](../images/ch34_rolling_sharpe.png)

*Figure 34.1. Sharpe ratio over the previous 365 days. Each coin spent long stretches above +1 and below −1; a one-year Sharpe ratio is mostly a description of the regime.*

A Sharpe ratio is an estimate with a large error. A rough rule for its standard error is √((1 + S² ÷ 2) ÷ years). For ETH's 0.54 over six years that is about 0.44, so the honest statement is that ETH's true Sharpe ratio over this period lies somewhere between about −0.3 and +1.4. Over one year the error is about 1.0, which is why the rolling values in the figure swing from +2.4 to −1.2 for ETH alone. Two consequences:

- **Do not rank strategies by a one-year Sharpe ratio.** A difference of 0.3 between two strategies over a year or two is noise.
- **Ask what the Sharpe ratio hides.** Selling options or running a grid produces a smooth, high Sharpe ratio until the rare day that wipes out years of gains. A high ratio with negative skew is a warning, not a recommendation.

## 34.4 Drawdown: peak, trough, recovery

![Figure 34.2. Top: ETH with its running peak. Bottom: the 'underwater' chart, the percentage below the previous peak on every day. ETH's deepest drawdown fell 79% in 222 days and took another 1,161 days to recover.](../images/ch34_underwater.png)

*Figure 34.2. Top: ETH with its running peak. Bottom: the 'underwater' chart, the percentage below the previous peak on every day. ETH's deepest drawdown fell 79% in 222 days and took another 1,161 days to recover.*

A drawdown is any fall from a previous high. The words used to describe one:

| Term | Meaning | ETH's deepest, 2021–2025 |
|---|---|---|
| Peak | The high before the fall | 4,808 on 8 November 2021 |
| Trough | The lowest point before a new high | 995 on 18 June 2022 |
| Depth (peak to trough) | Trough ÷ peak − 1 | −79% |
| Time to trough | Days from peak to trough | 222 days |
| Recovery time | Days from trough back to the old peak | 1,161 days, to 22 August 2025 |
| Underwater period | Peak to recovery | 1,383 days, almost four years |
| Gain needed to recover | 1 ÷ (1 + depth) − 1 | +383% |

| Drawdown | Gain needed to get back |
|---|---|
| −10% | +11% |
| −20% | +25% |
| −33% | +50% |
| −50% | +100% |
| −75% | +300% |
| −90% | +900% |

The asymmetry is the reason drawdown control matters more than return chasing. ETH's drawdowns deeper than 25% since 2021 were: −27% in February 2021, −57% from May to July 2021, −79% from November 2021 to June 2022, and −73% from August 2025 to the 5 December 2026 low, which has not yet recovered. Three measures summarise a whole history of drawdowns rather than the single worst: the average drawdown, the Ulcer index (the root mean square of all daily drawdowns, which weights both depth and length), and the share of time spent below a given depth.

## 34.5 The tails: VaR, Expected Shortfall, skew and kurtosis

![Figure 34.3. ETH's daily returns since 2021 against a normal curve with the same volatility. Real returns cluster more tightly near zero and have far more extreme days.](../images/ch34_tails.png)

*Figure 34.3. ETH's daily returns since 2021 against a normal curve with the same volatility. Real returns cluster more tightly near zero and have far more extreme days.*

| Daily, 2021–2026 | BTC | ETH | SOL |
|---|---|---|---|
| 99% VaR (one day in a hundred is worse) | −8.3% | −10.9% | −12.8% |
| 99% Expected Shortfall (average of those days) | −11.1% | −14.3% | −19.2% |
| Worst day | −15.4% | −27.7% | −42.2% |
| Best day | +19.5% | +26.3% | +36.3% |
| Excess kurtosis (0 for a bell curve) | 4.1 | 5.2 | 6.4 |
| Share of up days | 49.5% | 51.1% | 49.8% |

ETH fell more than 10% in a day 30 times in six years. A normal curve with the same volatility expects about 13. Excess kurtosis measures this: the higher it is, the more of the risk sits in rare, extreme days. Skew measures whether the extremes lean up or down; the coins have slightly positive daily skew, but leveraged positions and strategies that sell volatility or buy every dip have strongly negative skew.

## 34.6 Scenario analysis: three kinds

| Kind | Question | Example | Strength | Weakness |
|---|---|---|---|---|
| Historical replay | What if a past episode happened again to today's portfolio? | May 2021, June 2022, November 2022, late 2026 | Real moves, real correlations | The next crisis will differ |
| Hypothetical shock | What if prices move by set amounts? | ETH −30%, SOL −40%, funding +0.1% a day | Can test things that never happened | The shocks are guesses |
| Reverse stress test | What move would break the account? | The ETH fall that liquidates, or halves equity | Finds the weak point directly | Gives no probability |
| Monte Carlo | Across thousands of plausible paths, how often does it break? | Resampled one-year paths | Includes path effects and frequency | Only as good as the model |

## 34.7 Historical replay

| Worst move in the data | BTC | ETH | SOL |
|---|---|---|---|
| 1 day | −15% (13 Jun 2022) | −28% (19 May 2021) | −42% (9 Nov 2022) |
| 7 days | −33% (Jun 2022) | −42% (May 2021) | −61% (Nov 2022) |
| 30 days | −44% (Nov–Dec 2026) | −51% (May–Jun 2022) | −63% (Nov–Dec 2022) |
| 90 days | −59% (Apr–Jul 2022) | −70% (Apr–Jul 2022) | −76% (Apr–Jul 2022) |
| 365 days | −76% (Nov 2021–Nov 2022) | −77% (Nov 2021–Nov 2022) | −95% (Nov 2021–Nov 2022) |

These are the minimum scenarios worth running. The first two rows test margin and liquidation: a position that cannot survive a 28% day or a 42% week is betting the account on that not happening again. The last two rows test the plan itself: whether the holding, the funding cost and the investor's nerve can last through a year in which the asset loses three-quarters of its value.

![Figure 34.4. ETH positions opened at two major peaks with the size kept unchanged, at four leverages. The crosses mark liquidation. Only the unleveraged holding survived either episode.](../images/ch34_replay.png)

*Figure 34.4. ETH positions opened at two major peaks with the size kept unchanged, at four leverages. The crosses mark liquidation. Only the unleveraged holding survived either episode.*

| Opened at the peak and never reduced | From 8 Nov 2021 | From 22 Aug 2025 |
|---|---|---|
| 1× (no leverage) | 21% of equity left at the June 2022 low | 32% left on 18 Dec 2026 |
| 2× | Liquidated 22 Jan 2022 | Liquidated 1 Feb 2026 |
| 3× | Liquidated 7 Jan 2022 | Liquidated 13 Nov 2025 |
| 5× | Liquidated 13 Dec 2021 | Liquidated 25 Sep 2025 |

The replay shows what a scenario adds to a ratio. A 2× position on ETH has an expected return and a Sharpe ratio; it also has a fall of about 49% that ends it, and that fall happened twice in five years. Leveraged holders who survived these episodes did so by reducing size on the way down or adding margin, which is what the leverage rules of Chapter 26 and the power-curve rules of Chapter 43 are for.

## 34.8 Hypothetical shocks on a scenario grid

![Figure 34.5. Illustrative account of 10,000: 7,000 USDC margin carrying a 14,000 ETH perp long, plus 3,000 of SOL held as spot. Each cell is the change in total equity for one pair of moves.](../images/ch34_grid.png)

*Figure 34.5. Illustrative account of 10,000: 7,000 USDC margin carrying a 14,000 ETH perp long, plus 3,000 of SOL held as spot. Each cell is the change in total equity for one pair of moves.*

A grid of two shocks shows combinations a single number hides. In the example the ETH perp dominates: a 30% ETH fall costs 42% of equity whatever SOL does, and a 50% fall liquidates the perp. SOL adds or subtracts at most about 18 points. The grid also shows that diversification between the two is weak where it matters: the bad cells are in the bottom-left corner, where both fall together, which is the most common crash pattern.

Price is only one axis. A useful hypothetical set also includes:

- **Funding shock:** funding at 0.1% a day for 30 days costs a 14,000 position about 420 USDC, with no price move.
- **Liquidity shock:** spreads ten times wider and books a tenth as deep for a day; what does an exit cost?
- **Correlation shock:** every crypto correlation goes to 0.95, as in March 2020 and November 2022.
- **Venue and stablecoin shocks:** a venue freezes withdrawals, or a stablecoin trades at 0.90 for a week.
- **Operational shocks:** a lost phone while travelling, a compromised key, a bot that keeps trading after an error.

## 34.9 Reverse stress testing

![Figure 34.6. Equity change against an ETH fall for an isolated long at different leverages, with 2% maintenance margin. The lines end where the position is liquidated.](../images/ch34_reverse.png)

*Figure 34.6. Equity change against an ETH fall for an isolated long at different leverages, with 2% maintenance margin. The lines end where the position is liquidated.*

Reverse stress testing starts from the outcome and works back to the move. For an isolated long the liquidation move is about (1 ÷ leverage − maintenance margin) ÷ (1 − maintenance margin): about 49% at 2×, 32% at 3×, 18% at 5× and 8% at 10×. Then compare those numbers with the historical table: a 5× position is ended by a move ETH made in a single day in May 2021, and a 3× position by a move it made in a week. The second question is softer but often more important: what move would make you abandon the plan? For many people that is a 50% fall in equity, which at 2× is only a 25% move in ETH.

## 34.10 Monte Carlo: paths, not points

![Figure 34.7. Left: 2,000 one-year paths built by resampling real ETH days in 20-day blocks, which keeps volatility clusters. Right: the worst drawdown inside each year, for 1×, 2× and 3× exposure kept constant by daily rebalancing.](../images/ch34_montecarlo.png)

*Figure 34.7. Left: 2,000 one-year paths built by resampling real ETH days in 20-day blocks, which keeps volatility clusters. Right: the worst drawdown inside each year, for 1×, 2× and 3× exposure kept constant by daily rebalancing.*

| One year ahead, resampled from 2021–2026 | 1× | 2× constant | 3× constant |
|---|---|---|---|
| Median worst drawdown inside the year | −55% | −85% | −97% |
| Worst 5% of years | −80% or worse | −98% or worse | about −100% |
| Chance of a drawdown worse than −50% | 61% | 98% | 100% |
| Chance of a drawdown worse than −80% | 5% | 62% | 92% |

The paths end, in the middle, about where they started: the median one-year result is +2%, with a 5% chance of ending below 30% of today's value and a 5% chance of ending above 370%. But almost every path has a deep hole on the way. This is the difference between end-point analysis and path analysis: a leveraged plan that looks fine on the yearly result can be liquidated in the hole. The resampling uses only days that happened in 2021–2026, so it cannot produce a day worse than −28%; adding synthetic shocks on top is a sensible extra test.

## 34.11 A scenario report on one page

| Line | Example (illustrative account of Section 34.8) |
|---|---|
| Equity and exposure | 10,000; ETH perp 14,000 (1.4×), SOL 3,000 (0.3×); net delta 1.7× equity |
| Normal bad day (one-day 99% VaR) | about 1,260 parametric, 1,530 historical last year, 1,850 since 2021 |
| Worst historical day replayed (19 May 2021) | ETH −28%, SOL −38%: about −5,000 (−50%) |
| Worst historical week replayed (5–12 Nov 2022) | ETH −23%, SOL −61%: about −5,000 (−50%) |
| Move that liquidates the perp | ETH −49% |
| Move that halves equity | ETH −30% with SOL −30% |
| Monte Carlo: chance of a −50% drawdown within a year | about 94% (exposure kept constant) |
| Action | Reduce the perp or add margin until the worst week costs less than the agreed limit |

The report ends with an action because scenario analysis is not a forecast. It is a way to decide, in a calm moment, how much damage is acceptable, and to size the portfolio so the plausible disasters stay inside that limit.

> **In one line.** Judge results by return per unit of pain (Sharpe, Sortino, Calmar and the drawdown record), treat any ratio from a short period as a rough estimate, and size positions by what the worst replayed and imagined scenarios would do, not by what the averages say.
