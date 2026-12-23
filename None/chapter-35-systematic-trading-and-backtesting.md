# Chapter 35 · Systematic trading and backtesting

A systematic strategy is one where rules decide everything: when to enter, how much, how to execute and when to exit. The rules can be run by a program or by a disciplined person; what matters is that they are written down before the trade and tested on data. This chapter describes the common families of systematic strategies, how signals become sized orders, and how to test a strategy honestly, with a five-year example on ETH that shows both what rules can do and how easily a backtest flatters them. It uses the execution methods of Chapter 19 and the measures of Chapter 27.

## 35.1 Discretionary, systematic and in between

|  | Discretionary | Rule-based by hand | Fully automated |
|---|---|---|---|
| Who decides | The trader, case by case | Written rules, applied by the trader | A program |
| Strength | Uses context no rule captures | Discipline with judgement on exceptions | Consistent, fast, never tired |
| Weakness | Mood, fatigue, inconsistency | Can drift from the rules | Breaks when the market or the code does |
| Can be backtested | No | Partly | Yes |
| This book | Context reading (Section A) | Playbook cards (Chapter 37) | Close-based exit bots, alerts (Chapters 21 and 41) |

## 35.2 The pipeline

![Figure 35.1. Every systematic strategy has the same stages, from data to monitoring. Most of the edge, and most of the failures, sit in the middle three.](../images/ch33_pipeline.png)

*Figure 35.1. Every systematic strategy has the same stages, from data to monitoring. Most of the edge, and most of the failures, sit in the middle three.*

Each stage can be designed and tested on its own. A good signal with poor sizing loses money; a weak signal with sound sizing and cheap execution can survive for years. Beginners spend most of their time on signals; experienced systematic traders spend most of theirs on sizing, costs and monitoring.

## 35.3 The main families of systematic strategies

| Family | Idea | Typical rule | Works in | Fails in |
|---|---|---|---|---|
| Trend following (time-series momentum) | Prices that are rising tend to keep rising for a while | Long when price is above its 50- or 200-day average; or buy a 20-day high | Long trends, both bull and bear | Ranges: many small losses (whipsaw) |
| Cross-sectional momentum | The strongest coins keep outperforming the weakest | Each month hold the top few coins by 3-month return | Rotations within a bull market | Sharp reversals and crashes, when leaders fall hardest |
| Mean reversion | Stretched prices come back toward an average | Buy two standard deviations below the 20-day average, sell at the average | Ranges | Trends: buys every step of a decline |
| Pairs and statistical arbitrage | Two related prices drift apart and come back | Long ETH / short BTC when the ratio is unusually low | Stable relationships | Structural shifts in the relationship |
| Carry and basis | Collect funding or the futures basis | Long spot, short perp when funding is high (Chapter 32) | Calm and bull markets | Funding flips, margin calls on one leg |
| Market making | Earn the spread by quoting both sides | Bids and asks around a fair price, inventory limits | Stable, liquid markets | Fast moves: the maker is run over |
| Grid and DCA bots | Buy lower, sell higher at fixed steps; or buy on a schedule | A buy and a sell every 2% inside a range | Ranges (grid); long-term accumulation (DCA) | Trends against the grid |
| Volatility strategies | Sell or buy options when implied and realised volatility differ | Sell premium when implied far exceeds realised | Calm markets | Crashes: short volatility loses big |
| Event-driven | Trade predictable flows around known events | Position ahead of index changes, unlocks, expiries | Repeated, mechanical events | When the event is fully priced in |

The families pull in different directions. Trend following and mean reversion are opposite bets on the same price; which one pays depends on the regime (Chapter 12). Many professional systems hold both, sized so that each carries the other through its bad years.

## 35.4 From signal to size

| Method | Position size | Strength | Weakness |
|---|---|---|---|
| Fixed fraction | A set share of equity per trade | Simple | Ignores volatility: risk swings with the market |
| Fixed risk | Risk budget ÷ stop distance (Chapter 24) | Risk per trade constant | Needs a stop for every trade |
| Volatility targeting | Target volatility ÷ realised volatility, capped | Smaller in wild markets, larger in calm ones | Late at turning points |
| Signal-scaled | Size grows with the signal's strength | Uses more information | Easy to overfit |
| Fractional Kelly | A fraction of the growth-optimal bet (Chapter 25) | Ties size to edge | The edge is never known precisely |

A worked example of volatility targeting: with a target of 40% a year and ETH's realised volatility over the last 30 days near 80%, the position is 40 ÷ 80 = 0.5 of equity. If volatility falls to 50%, it rises to 0.8, capped at 1. The position shrinks automatically when the market is dangerous, which is the main reason the method is popular.

## 35.5 A five-year test on ETH

Five simple rules were run on ETH's daily closes on Binance from January 2021 to 18 December 2026. Each rule decides at the close and trades at the next day's price, pays 0.1% on every change of position, and holds no leverage. Funding is ignored, as if the rules traded spot.

![Figure 35.2. Growth of 1 under five rules, on a log scale. The trend rules stayed out of most of 2022's decline and of the late-2025 to 2026 fall; the mean-reversion rule kept buying declines that kept going.](../images/ch32_backtest.png)

*Figure 35.2. Growth of 1 under five rules, on a log scale. The trend rules stayed out of most of 2022's decline and of the late-2025 to 2026 fall; the mean-reversion rule kept buying declines that kept going.*

| Rule | Growth of 1 | Yearly return | Worst drawdown | Volatility | Sharpe ratio | Time in market |
|---|---|---|---|---|---|---|
| Buy and hold | 2.08× | 13.1% | −79% | 77% | 0.54 | 100% |
| Long above the 50-day average | 3.67× | 24.4% | −55% | 49% | 0.69 | 48% |
| Long above the 200-day average | 2.97× | 20.1% | −42% | 42% | 0.64 | 44% |
| 50-day rule, sized to 40% volatility | 3.35× | 22.5% | −35% | 30% | 0.82 | 48% |
| Buy 2 s.d. below the 20-day average, sell at it | 0.65× | −6.9% | −72% | 44% | negative | 28% |

![Figure 35.3. The same results as drawdowns. Buy and hold spent most of these six years more than 40% below its previous high; the volatility-sized trend rule rarely went below −30%.](../images/ch33_drawdowns.png)

*Figure 35.3. The same results as drawdowns. Buy and hold spent most of these six years more than 40% below its previous high; the volatility-sized trend rule rarely went below −30%.*

Three lessons stand out. The trend rules did not mainly earn more; they lost less, cutting the worst drawdown from −79% to between −35% and −55%. Volatility sizing gave the smoothest ride, with the best Sharpe ratio, by holding less when ETH was wildest. And the mean-reversion rule lost a third of its capital, because ETH spent these years in long trends: buying stretched declines is a range strategy, and this was not a range market.

## 35.6 How fragile a backtest is

![Figure 35.4. The trend rule with every average length from 20 to 250 days. Blue bars beat buy and hold. A 60-day average turned 1 into 4.69; a 110-day average into 1.00.](../images/ch32_params.png)

*Figure 35.4. The trend rule with every average length from 20 to 250 days. Blue bars beat buy and hold. A 60-day average turned 1 into 4.69; a 110-day average into 1.00.*

The 50-day result looks like a discovery until the neighbours are shown. Lengths of 40 to 60 days did very well, 70 to 180 days mostly lagged buy and hold, and 190 to 210 did well again. Nothing about ETH explains why 60 days should work and 110 should not; the differences come from where a handful of trend changes happened to fall. Choosing the best bar after seeing the chart is overfitting: the backtest is then describing the past, not testing a rule.

## 35.7 Walk-forward: choose on one period, test on the next

![Figure 35.5. Grey: results in 2021–2023, used to pick the length. Blue: the same lengths in 2024–2026, never seen when choosing. The best length in the first period (200 days) was only average in the second.](../images/ch33_walkforward.png)

*Figure 35.5. Grey: results in 2021–2023, used to pick the length. Blue: the same lengths in 2024–2026, never seen when choosing. The best length in the first period (200 days) was only average in the second.*

|  | 2021–2023 (choose) | 2024–2026 (test) |
|---|---|---|
| Best length chosen in 2021–2023 (200 days) | 2.17× | 1.37× |
| Buy and hold | 1.61× | 0.66× |
| Best length in hindsight for 2024–2026 (40 days) | — | 3.13× |
| Median of all lengths tested | — | 1.42× |

The honest reading has two halves. As a class, trend filters helped in 2024–2026: almost every length beat buy and hold in a period when ETH lost a third of its value, because they stepped aside during the declines. But the specific setting that looked best in the first period was not best in the second. The edge, if there is one, belongs to the idea, not to the parameter.

## 35.8 Costs decide more than they seem to

| Cost per change of position | 50-day rule, growth of 1 | Against buy and hold (2.08×) |
|---|---|---|
| 0% (no costs) | 4.09× | Far ahead |
| 0.1% (maker fees, tight spread) | 3.67× | Ahead |
| 0.3% (taker fees and slippage) | 2.96× | Ahead, by less |
| 0.6% (thin markets, careless execution) | 2.13× | About level |

With 108 changes in six years, every 0.1% of cost removes a noticeable slice of the result. A faster rule with more trades would be hit harder. This is where Chapter 19 meets this one: execution is part of the strategy, and a backtest that assumes free trading is testing a different strategy from the one that will run.

## 35.9 Pairs and mean reversion: when the relationship moves

![Figure 35.6. ETH/BTC since 2021 and its 60-day z-score. The ratio fell from about 0.088 in December 2021 to 0.018 in April 2025, and stood near 0.033 in December 2026 with the z-score close to +3.](../images/ch32_ethbtc.png)

*Figure 35.6. ETH/BTC since 2021 and its 60-day z-score. The ratio fell from about 0.088 in December 2021 to 0.018 in April 2025, and stood near 0.033 in December 2026 with the z-score close to +3.*

A classic pairs rule buys ETH against BTC when the ratio's z-score falls below −2 and sells when it rises above +2, closing at zero. Tested on these six years with 0.2% cost per change, it turned 1 into 0.32. The signal fired often and looked right in every individual chart, but the ratio itself was in a four-year downtrend: each 'cheap' reading became cheaper. Mean reversion needs a relationship that reverts. Before trading a pair, test that it does (for example with a stationarity test), cap the holding time, use a stop on the spread, and stop trading it when the relationship breaks.

## 35.10 Grid trading in a range and in a trend

![Figure 35.7. The same grid logic, buying one unit at each level below the previous close and selling it one step higher, on ETH's daily candles in two periods. Approximate: daily candles hide the order of moves within each day.](../images/ch33_grid.png)

*Figure 35.7. The same grid logic, buying one unit at each level below the previous close and selling it one step higher, on ETH's daily candles in two periods. Approximate: daily candles hide the order of moves within each day.*

| Period | Grid | Round trips | Profit taken (per unit) | Units still held | Open result | Net |
|---|---|---|---|---|---|---|
| Range, 6–18 Dec 2026 | 1,340–1,520, every 30 | 16 | +480 | 1 | +86 | about +570 |
| Trend, 8 Oct – 21 Nov 2026 | 1,550–2,400, every 50 | 24 | +1,200 | 17 | −5,244 | about −4,040 |

A grid looks like a money machine in a range: steady small profits and nothing left over. In a trend it still books profits on every bounce, which makes its statements look good, while it accumulates a growing position of units bought on the way down. The realised profit is real; so is the open loss, and it is larger. Every grid needs a rule that ends it when the range breaks, which is the same rule as Chapter 22's 'range only'.

## 35.11 Backtesting pitfalls

| Pitfall | How it creeps in | Guard |
|---|---|---|
| Look-ahead bias | Using a close to decide a trade at that same close; using data published later | Decide on data available before the trade; trade at the next price |
| Overfitting | Trying many settings and keeping the best | Few parameters, broad plateaus, walk-forward tests |
| Survivorship | Testing only coins that exist today | Include delisted and failed assets |
| Costs ignored | No fees, spread, slippage or funding | Model realistic costs, then double them as a check |
| Fill assumptions | Assuming limits fill whenever price touches them | Require price to trade through the level |
| Capacity | Ignoring that size moves the price | Cap trades at a small share of volume (19.1) |
| One regime | A test period that was all bull or all range | Test across bull, bear, range and crash (Chapter 12) |
| Data errors | Bad ticks, missing days, wrong time zones | Check outliers; compare with a second source |
| Too few trades | Dozens of trades presented as proof | Chapter 26: hundreds are needed for small edges |

## 35.12 Measures worth reporting

| Measure | Formula in words | Read it as |
|---|---|---|
| Yearly return (CAGR) | Compound growth per year | What it earned |
| Worst drawdown | Largest fall from a previous high | What it would have felt like |
| Volatility | Standard deviation of returns, per year | How bumpy the ride was |
| Sharpe ratio | Average yearly return ÷ volatility | Return per unit of risk; above 1 is good for one asset |
| Sortino ratio | Return ÷ downside volatility only | Like Sharpe, without penalising rises |
| Calmar ratio | Yearly return ÷ worst drawdown | Return per unit of pain |
| Turnover and time in market | Trades per year; share of days invested | Cost sensitivity and exposure |

Chapter 27 explains each of these measures in depth, with their weaknesses and real values for BTC, ETH and SOL.

## 35.13 A credible backtest, step by step

1. **Write the rule and its reason before looking at results.** A rule without a reason is a pattern search.
1. **Split the data:** choose settings on the first part, test once on the rest.
1. **Model costs realistically,** then check the result survives doubling them.
1. **Show the neighbours:** results for nearby settings should be similar.
1. **Test across regimes and assets** that the rule claims to work on.
1. **Compare with simple benchmarks:** buy and hold, and a random entry with the same exits.
1. **Report drawdowns and losing streaks** as prominently as returns.

## 35.14 From backtest to live

| Stage | Size | Moves on when | Stops if |
|---|---|---|---|
| Paper trading | None | A month of signals match the backtest logic | Signals differ from the backtest |
| Small live | A quarter or less | Three months; live results inside the backtest's range | Drawdown exceeds the backtest's worst |
| Full | Planned size | Reviewed quarterly | Drawdown exceeds 1.5 × the backtest's worst, or the reason for the rule no longer holds |

Live results always trail the backtest a little: costs are higher, fills worse, and some of the backtest's edge was luck. A gap of a few percent a year is normal. A gap that grows month after month means the strategy, the code or the market has changed.

## 35.15 What a private trader can realistically automate

| Task | Worth automating? | Why |
|---|---|---|
| Alerts at plan levels | Yes | Cheap, reliable, removes screen time |
| Close-based exits (Chapter 21) | Yes, carefully | Removes visible stops; needs a tested bot and an agent key |
| Execution: TWAP, ladders | Yes, using the venue's tools | Built in, tested by many users |
| Power-curve steps and rebalancing (Chapter 43) | Yes, with limits | Mechanical by design |
| A trend or volatility-sizing rule on a core holding | Possibly | Slow, few trades, testable |
| Fast signals, market making, arbitrage | Rarely | Competes with professionals on speed and cost |

> **In one line.** A systematic strategy is a sized, executed, monitored rule, not a signal: test it on data it has not seen, with real costs, across regimes, and expect live results to be a little worse than the backtest.
