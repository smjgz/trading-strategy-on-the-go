# Chapter 12 · Five years of regimes in numbers

Chapters 10 and 11 describe regimes and cycles in words. This chapter measures them. Every day from 1 January 2021 to 18 December 2026 was labelled for BTC, ETH and SOL with one simple, written rule, and the labels were then counted: how much time each regime takes, how long one lasts, what it feels like to trade, and what tends to come after it. The point is not a perfect classifier. It is to replace a feeling ("this looks like a bull") with base rates you can check against.

![Figure 12.1. BTC, ETH and SOL daily closes (log scale), each day coloured by its regime. The first 200 days have no 200-day average, so they are left grey. Binance spot daily candles, 1 Jan 2021 to 18 Dec 2026 (SOL uses SOL/USDT).](../images/regime_timeline.png)

*Figure 12.1. BTC, ETH and SOL daily closes (log scale), each day coloured by its regime. The first 200 days have no 200-day average, so they are left grey. Binance spot daily candles, 1 Jan 2021 to 18 Dec 2026 (SOL uses SOL/USDT).*

## 12.1 How each day was labelled

The rule uses only information available at that day's close, so it can be run live, one day at a time.

| Regime | Condition at the daily close | In plain words |
|---|---|---|
| Crash | 7-day return worse than −2.5 × the 90-day daily volatility × √7; the label holds for 7 days | A fall far outside normal swings |
| Bull trend | Close above the 200-day average, 50-day above 200-day, 50-day higher than 20 days ago | Price, the medium trend and its slope all point up |
| Bear trend | Close below the 200-day average, 50-day below 200-day, 50-day lower than 20 days ago | All three point down |
| Range | Anything else | The signals disagree, or the trend has stalled |

- **Confirmation:** a new bull, bear or range label is adopted only after 5 straight days of the new signal, so a single close through an average does not flip it. A crash is adopted at once.
- **Volatility-scaled crash:** because the threshold uses each coin's own recent volatility, a 15% week counts as a crash for BTC but may be an ordinary week for SOL.
- **Deliberately simple:** the thresholds were chosen once, not tuned to make the history look good. Different settings move the boundaries by days or weeks; they do not change the overall picture.

## 12.2 How much time each regime takes

| Regime | BTC | ETH | SOL | Episodes (BTC / ETH / SOL) |
|---|---|---|---|---|
| Bull trend | 37% | 34% | 31% | 10 / 9 / 10 |
| Range | 30% | 30% | 33% | 23 / 20 / 27 |
| Bear trend | 29% | 31% | 31% | 15 / 12 / 16 |
| Crash | 5% | 5% | 5% | 10 / 10 / 10 |

Over these five and a half years the market spent roughly a third of its days in each of bull, range and bear, and one day in twenty in a crash. The three coins shared the same label on 57% of days. Note the episode counts: ranges are the most frequent regime but the shortest, which is why a trader who is mostly trading ranges feels the market changing character every few weeks.

## 12.3 How long each regime lasts

![Figure 12.2. Length of every regime episode, by coin. Black bars are medians; the label above each group gives the median and longest across all three coins.](../images/regime_durations.png)

*Figure 12.2. Length of every regime episode, by coin. Black bars are medians; the label above each group gives the median and longest across all three coins.*

| Regime | Median episode | Longest | What it means |
|---|---|---|---|
| Bull trend | 37–66 days | 186 (BTC), 135 (ETH), 197 (SOL) | Long and uneven: most bulls are 1–2 months, a few run 4–6 months and carry most of the gains |
| Range | 25–30 days | 48–60 days | About a month, rarely two; a range older than six weeks is unusual and near its end |
| Bear trend | 34–54 days | 64–78 days | One to two months per leg; long bear markets are several legs separated by ranges and crashes |
| Crash | 9–11 days | 13 days | Short by nature; the damage is done in about a week |

The asymmetry is the useful part. Bear legs are capped at about two and a half months each in this sample, while the best bull episodes lasted half a year. The 2026 bear market (Chapter 11) was not one long bear episode but three bear legs of 47–60 days on ETH, each followed by a range, a crash or a short bull, and a fourth that began on 12 December.

## 12.4 What each regime feels like

![Figure 12.3. Left: annualised volatility of daily returns in each regime. Right: correlation of daily returns between BTC and ETH, and BTC and SOL, grouped by BTC's regime.](../images/regime_features.png)

*Figure 12.3. Left: annualised volatility of daily returns in each regime. Right: correlation of daily returns between BTC and ETH, and BTC and SOL, grouped by BTC's regime.*

| Regime | Volatility (BTC / ETH / SOL) | Median daily high–low | Up days | Median distance from the all-time high (BTC / ETH / SOL) |
|---|---|---|---|---|
| Bull trend | 49% / 62% / 94% | 3.2% / 4.3% / 6.9% | 51% | −17% / −33% / −33% |
| Range | 49% / 69% / 87% | 3.3% / 4.6% / 6.1% | 47–50% | −30% / −47% / −55% |
| Bear trend | 49% / 66% / 87% | 3.4% / 4.5% / 5.9% | 49–52% | −48% / −62% / −69% |
| Crash | 97% / 124% / 179% | 5.7% / 7.7% / 8.5% | 42–46% | −51% / −62% / −74% |

- **Outside crashes, volatility barely tells regimes apart.** BTC ran at about 49% a year in bull, range and bear alike. A quiet market is not a safe market, and a busy one is not necessarily trending.
- **Crashes double everything:** volatility, the daily high–low and the size of the wicks. Stops and margin buffers set in normal weeks are too tight in a crash week (Chapters 20 and 29).
- **Diversification fails when it is needed.** BTC–ETH correlation rose from 0.78 in BTC bull phases to 0.93 in crashes; BTC–SOL from 0.64 to 0.77. Holding three coins in a crash is closer to holding one (Chapter 28).
- **Up days are about 50% in every regime.** What separates a bull from a bear is the size of the moves and how they stack, not how often price rises.

## 12.5 What comes next

Counting how each episode ended, across all three coins:

| After a … | Bull trend | Range | Bear trend | Crash | Episodes |
|---|---|---|---|---|---|
| Bull trend | — | 26 | 0 | 3 | 29 |
| Range | 27 | — | 23 | 20 | 70 |
| Bear trend | 0 | 33 | — | 7 | 40 |
| Crash | 2 | 9 | 19 | — | 30 |

- **Bulls and bears never flip directly.** Every bull ended in a range or a crash, and every bear in a range or a crash. The range is the hinge: when a trend ends, expect a range first, not the opposite trend.
- **Ranges break both ways, more often down in this sample.** Of 70 ranges, 27 ended in a bull and 43 in a bear or a crash. A range that follows a bull is a top being built more often than a pause.
- **Crashes usually start a bear leg rather than end one.** 19 of 30 crashes were followed by a bear trend and only 2 by a bull. The crash low is often not the end of the move in time, even when it is the low in price.

## 12.6 Sweeps and breakouts on the daily chart

A daily *sweep* here is a day that trades beyond the previous 10-day high (or low) but closes back inside; a *breakout* is a day that closes beyond it. Across all regimes and coins, about half of all pokes beyond a 10-day extreme closed back inside (50–52% in bull, range and bear). On the daily chart, a new 10-day high is a coin toss. The nine-sweeps-to-one-breakdown ratio of Chapter 20 belongs to intraday pokes of obvious local levels, where stop clusters sit; it does not carry over to daily highs and lows.

What happened over the next 7 days on ETH (median return, and the share of cases that were up):

| ETH regime | Up-sweep | Up-breakout | Down-sweep | Down-breakout |
|---|---|---|---|---|
| Bull trend | −1.2% · 41% (56) | +0.9% · 55% (69) | +0.3% · 55% (42) | +1.8% · 71% (28) |
| Range | −1.7% · 39% (49) | +1.4% · 54% (41) | −4.9% · 31% (48) | −2.5% · 37% (49) |
| Bear trend | −0.3% · 48% (52) | +1.4% · 58% (59) | +1.5% · 63% (30) | +1.7% · 66% (29) |
| Crash | — | — | −2.3% · 31% (13) | +4.0% · 67% (12) |

Counts in brackets. BTC shows the same pattern; SOL does too, except in bear legs (below). Read it with the caution of Chapter 25: most cells have 30–70 cases, enough to show a lean, not to bet a margin buffer on.

- **In a bull, a failed breakout is a warning.** Up-sweeps were followed by weakness (ETH −1.2%, SOL −2.3%), while true breakouts kept going. Sell a failed new high; hold a closed one.
- **In a daily range, a down-sweep did not mark the bottom.** On ETH it was followed by a median −4.9% over the next week, with only 31% of cases higher. Because most ranges in this sample broke down, buying a sweep of a daily range low is a bet on a bounce that needs a take-profit inside the range and a small size, not a refill of the core.
- **In a bear leg, sweeps of the low were usually bought.** 63% of ETH and of BTC down-sweeps were higher a week later; SOL was the exception (42%). Bear-market bounces are sharp, which is why selling the rally works better than shorting the low.

## 12.7 What the labels cannot do

The labels are built from 50- and 200-day averages, so they describe the last few months, not the next few weeks. The forward numbers show it: the median 30-day return after a bear-labelled day was *positive* (+4% to +6%), after a range day negative (−2% to −7%), and after a bull day about flat. By the time a bear is confirmed, much of the fall is already done; by the time a bull is confirmed, part of the rise is.

![Figure 12.4. ETH from May to 18 December 2026 with its 50- and 200-day averages, coloured by regime: a bull from September, two crashes in November and December, and a bear label from 12 December.](../images/regime_eth_now.png)

*Figure 12.4. ETH from May to 18 December 2026 with its 50- and 200-day averages, coloured by regime: a bull from September, two crashes in November and December, and a bear label from 12 December.*

**Where the market stood on 18 December 2026.** All three coins were labelled bear: ETH for 7 days, SOL 8, BTC 4. ETH closed at 1,516 against a 50-day average of 1,768 and a 200-day of 2,043; BTC at 45,742 against 60,901 and 69,055. A push through a short-term range top, such as ETH above 1,520 that weekend, happens inside this daily picture; it does not change it. Because the 50-day average keeps falling while the high prices of October drop out of it, the bear label would last into early February 2027 even if ETH simply held 1,570 (late January at 1,800, mid-February at 1,500). That would be a leg of about 55 days, at the long end of the typical 34–54. The most likely next label, from the table in 10.5, is a range.

## 12.8 Where a long-only holder makes and loses money

Most retail traders are net long: they own coins, or hold leveraged longs, and almost never short. So a fair question is whether they simply have to wait for a bull market to make money. To answer it, imagine holding one coin every day from July 2021 and credit each day's gain or loss to the regime label known at the previous close: the label you would have seen when deciding whether to keep holding.

![Figure 12.5. Growth of one coin held only on the days of each regime (log scale), by the label at the previous close. Before fees and funding.](../images/regime_longonly.png)

*Figure 12.5. Growth of one coin held only on the days of each regime (log scale), by the label at the previous close. Before fees and funding.*

| Days labelled … | BTC | ETH | SOL |
|---|---|---|---|
| Bull trend | +42% | +52% | +564% |
| Range | +4% | −76% | −73% |
| Bear trend | +35% | +73% | +28% |
| Crash | −25% | +35% | +4% |
| Whole period, held throughout | +48% | −17% | +136% |

The regime results multiply together to give the whole period: for ETH, 1.52 × 0.24 × 1.73 × 1.35 ≈ 0.83, a 17% loss. Read the table as a map of where a holder's money was made and where it was given back.

## Lesson 1 · The money is made in a few bull runs

Almost all of SOL's gain came on bull days, and most of it in two runs of about four and six months (Figure 12.2). A net-long trader who sells the core early in a bull, or trades in and out of it, risks missing the few weeks that pay for everything else. In a bull trend the main job is to stay in, at full planned size.

## Lesson 2 · The money is lost in the range after a bull, and in a handful of days

Range days cost a long ETH or SOL holder about three-quarters of the position. Two things drive it. First, the ranges that follow a bull are tops being built: held through them, ETH lost 74% and SOL 84%, while the other ranges, mostly bases after bear legs, cost ETH 10% and earned SOL 68%. (BTC did not show this split: its ranges were roughly flat either way.) Second, crashes start from ranges. The day that triggers a crash is still counted under the range label, because the crash is only known at that day's close, and those 6–7 days alone cost BTC 22%, ETH 45% and SOL 58%.

| Range days held | BTC | ETH | SOL |
|---|---|---|---|
| Ranges after a bull (tops forming) | +9% | −74% | −84% |
| Other ranges (mostly bases after a bear leg) | −5% | −10% | +68% |
| Of all range days: the 6–7 crash-trigger days | −22% | −45% | −58% |

This is the arithmetic that hurts retail most. A 76% loss needs a 317% gain to get back to even, so losing less in the bad phases is worth more than catching every good day. Leverage makes it worse: the crash-trigger days are exactly the days that liquidate leveraged longs, and a liquidated position is not there for the next bull run.

## Lesson 3 · By the time a bear is obvious, the worst is often over

Bear-labelled days were *positive* for all three coins. The label needs the 50-day average to fall below the 200-day and keep falling, which takes weeks, so it arrives after the top-building range and the crash have done their damage. What follows are sharp bear-market rallies. The common retail pattern, fully long through the top and then selling in despair once the bear is plain to see, does both things at the wrong time.

## So, do net-long traders have to wait for the bull?

For profit, largely yes: with a long-only book, the bull runs are where the gains come from. But the difference between traders who come out ahead and those who do not is decided mostly outside the bull, by how little they give back. Put another way: make the money in the bull; outside it, lose as little as possible and stay alive with enough size to be there for the next one.

| Phase | A net-long trader's job | Common retail mistake |
|---|---|---|
| Bull trend | Hold the core at full planned size; buy pullbacks | Selling early, or trading the core away |
| Range after a bull | Cut leverage; take profit into the range top; widen the margin buffer | Adding on every dip, with leverage, because 'it's still a bull' |
| Crash | Survive: no new longs for a week; expect all coins to fall together | Being liquidated on the trigger day |
| Bear trend | Hold the reduced core; sell rallies, rebuild slowly on sweeps of the low | Capitulating late, near the low |
| Range after a bear (the base) | Rebuild along the power curve (Chapter 42); be patient | Giving up from boredom just before the next bull |

> **Do not read Figure 12.5 as a strategy.** It is tempting: skipping range days would have turned ETH's −17% into about +250%. But it is one sample, measured after the fact on one set of thresholds, before fees, funding and the whipsaw of switching in and out. Its lesson is about risk, which part of a cycle to fear, not a timing system (Chapter 25).

## 12.9 Using it

| Daily regime | What tends to work | What to avoid |
|---|---|---|
| Bull trend | Buy pullbacks and closed breakouts; let the core run; add along the power curve (Chapter 42) | Shorting new highs; selling the core on the first range |
| Range | Trade the edges with a take-profit inside the range; size small; expect about a month | Treating a range after a bull as a pause; refilling the core on a sweep of the low |
| Bear trend | Sell into rallies; buy sweeps of the low only for the bounce; keep the margin buffer wide | Calling the bottom with size; tight stops inside bear-market bounces |
| Crash | Cut leverage, widen buffers, wait 7 days after the last trigger; expect everything to move together | New longs in the first week; relying on diversification across coins |

1. Each weekend, note for BTC and your coin: close vs 200-day, 50-day vs 200-day, and whether the 50-day is rising.
1. Check the crash trigger: the 7-day move against the coin's own recent volatility.
1. Name the regime and its age. A range older than six weeks or a bear leg older than two months is late.
1. Pick the setups from the table above; drop the rest until the label changes.
1. Decide per timeframe: the 4h chart can trend inside a daily range (Appendix A, regime test).

> **In one line.** Roughly a third of the time each is bull, range and bear, with a crash one day in twenty. Trends never flip straight into their opposite, ranges last about a month and usually decide the next leg, and the daily label tells you which tools to use, not where price goes next.
