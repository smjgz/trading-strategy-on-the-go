# Chapter 11 · Calendar cycles: the week, the month and the year

Traders talk about "weak weekends", "red Decembers" and "Q1 rallies" as if the calendar moved prices. This chapter tests those beliefs on the same five and a half years of Binance daily candles used in Chapter 10, at three scales: the weekly cycle (day of the week), the monthly cycle (part of the month and options expiry) and the yearly cycle (month of the year and the year-end). Each pattern is then read against the market regime and the macro forces behind it, and graded by how much weight it can carry.

## 11.1 How to read the numbers

- **Days are UTC days.** A Binance daily candle runs from 08:00 to 08:00 Singapore time, so "Sunday" covers Sunday morning to Monday morning in Asia, including the Sunday-evening reopening of US futures.
- **Every pattern is tested by shuffling.** The day or month labels are shuffled 4,000 times and the pattern measured again each time. If shuffled labels produce a pattern as strong as the real one often, the real one is probably noise.
- **Three grades.** *Solid*: large, consistent across all three coins and with a clear mechanical cause. *Lean*: consistent and passes the shuffle test, but found by looking at many cells, so it may not repeat. *Noise*: does not survive the test. Chapter 24 explains why looking at many cells inflates false finds.

## 11.2 The weekly cycle

![Figure 11.1. Median daily high–low range and volume relative to its 28-day average, by weekday. January 2021 to 18 December 2026, Binance spot.](../images/cal_weekly.png)

*Figure 11.1. Median daily high–low range and volume relative to its 28-day average, by weekday. January 2021 to 18 December 2026, Binance spot.*

| Day | High–low range (BTC / ETH / SOL) | Volume vs normal | Up days | Average return |
|---|---|---|---|---|
| Mon | 4.2% / 5.4% / 7.6% | 1.01× | 50% | +0.12% |
| Tue | 3.9% / 5.1% / 7.0% | 0.99× | 49% | −0.11% |
| Wed | 4.2% / 5.5% / 7.4% | 1.02× | 51% | +0.39% |
| Thu | 3.9% / 5.1% / 7.1% | 0.97× | 45% | −0.32% |
| Fri | 4.2% / 5.3% / 7.4% | 1.01× | 51% | +0.02% |
| Sat | 1.9% / 3.1% / 4.8% | 0.54× | 53% | +0.15% |
| Sun | 2.8% / 3.9% / 5.7% | 0.63× | 52% | +0.27% |

- **Solid: the weekend is half a market.** Saturday trades at about 55% of normal volume and half the normal range; Sunday a little more as Asia and US futures reopen. The cause is mechanical: spot ETFs, CME futures, banks and most fiat on-ramps are closed, and many desks are offline. Thinner books mean a given order moves price further, which is why the book's margin rule asks for a wider buffer at weekends (Chapter 36).
- **Noise, at most a lean: the weekday return pattern.** Thursday was the weakest day for BTC and ETH and Wednesday the strongest. Thursday alone passes the shuffle test for BTC and ETH (p ≈ 0.01–0.02, not for SOL), but the whole seven-day pattern does not convincingly (p ≈ 0.07 for BTC and ETH, 0.8 for SOL). Wednesdays include US Fed decisions, which may explain part of it; do not build a strategy on day-of-week returns.
- **Noise: weekend moves do not carry into Monday.** Monday went the same way as the weekend about half the time (47–50%). After the biggest quarter of weekend moves, Monday reversed slightly more often than not (54–56%), a small lean against chasing a weekend breakout before Monday's volume confirms it.

## 11.3 The weekend in each macro picture

![Figure 11.2. Average daily return by weekday, split by BTC's regime (Chapter 10) at the previous close, averaged over BTC, ETH and SOL. Cell counts in brackets; the crash row has only 13–16 days per cell.](../images/cal_weekday_regime.png)

*Figure 11.2. Average daily return by weekday, split by BTC's regime (Chapter 10) at the previous close, averaged over BTC, ETH and SOL. Cell counts in brackets; the crash row has only 13–16 days per cell.*

Whether the weekend is "weak" depends on the market around it. In a bull trend or a range, weekends were calm and slightly positive. In a bear leg, Saturday bounced (+0.58%) and Sunday gave it back and more (−0.79% on average). The weak bear-market Sunday showed up in all three coins and passes the shuffle test for each (p ≈ 0.02–0.035), so it is a lean worth knowing.

- **Why it fits the macro picture.** In a bear leg, holders are nervous about the week ahead. Sunday is when US futures reopen and Asia prepares for Monday, with thin books and no ETF buyers to absorb selling. De-risking before the week, and stop hunts in thin liquidity, push prices down; the Saturday bounce is often the liquidity they sell into.
- **The crash row is too small to read.** With 13–16 days per cell, a single event decides each number.
- **How to use it.** In a bear regime, avoid adding on Saturday strength, rest bids for Sunday night and Monday morning in Asia, and keep the weekend buffer wide. In a bull regime, weekend weakness is not a pattern to fear.

## 11.4 The monthly cycle

![Figure 11.3. Left: average daily return in each part of the month. Right: median high–low range on the last Friday of the month (monthly options expiry, 08:00 UTC) against other Fridays.](../images/cal_monthly.png)

*Figure 11.3. Left: average daily return in each part of the month. Right: median high–low range on the last Friday of the month (monthly options expiry, 08:00 UTC) against other Fridays.*

- **Lean: the first three days of the month were the strongest.** ETH averaged +0.37% a day and SOL +0.54% on days 1–3, BTC +0.09%. A plausible cause is money that arrives on a schedule: monthly savings plans, salaries and new-month allocations. BTC's last two days of the month were weak (41% up). The effect is small next to normal daily moves.
- **Solid enough to use: expiry Fridays are quieter, not wilder.** On monthly options-expiry Fridays the median range was smaller than on other Fridays (BTC 4.1% vs 4.3%, ETH 4.9% vs 5.6%, SOL 7.0% vs 7.6%), and quarterly expiries were no different. Large open option positions tend to pin price near popular strikes into the settlement; the move, if any, tends to come after it. Do not expect expiry fireworks; expect a pin.

## 11.5 The yearly cycle

![Figure 11.4. Monthly returns (%) for each coin and year. Blue months rose, red months fell; December 2026 is still open and left blank.](../images/cal_yearly.png)

*Figure 11.4. Monthly returns (%) for each coin and year. Blue months rose, red months fell; December 2026 is still open and left blank.*

| Month | Median (all coins) | Up | Month | Median (all coins) | Up |
|---|---|---|---|---|---|
| Jan | +0.4% | 56% | Jul | +11.2% | 78% |
| Feb | +0.7% | 61% | Aug | −6.9% | 44% |
| Mar | +10.7% | 72% | Sep | +4.7% | 72% |
| Apr | +1.3% | 50% | Oct | +7.0% | 56% |
| May | −2.9% | 39% | Nov | −11.8% | 44% |
| Jun | −9.0% | 22% | Dec | −6.6% | 20% |

Eighteen observations per month (three coins over six years; fifteen for December). December rose only 3 times in 15, June 4 in 18; March and July were the best. Taken together, the month of the year explains about 9% of the variation in monthly returns, and the shuffle test puts that at the edge of chance (p ≈ 0.06): one boom year (2021) and one bust year (2022) shape most columns. The month is a weak signal. The regime and the liquidity behind it (Chapters 10 and 15) are the strong ones.

| Year-end | BTC: 15–31 Dec → 1–10 Jan | ETH: 15–31 Dec → 1–10 Jan | SOL: 15–31 Dec → 1–10 Jan |
|---|---|---|---|
| 2021–22 | −4.4% → −9.5% | −4.7% → −16.1% | +5.4% → −20.1% |
| 2022–23 | −7.1% → +5.4% | −8.5% → +11.7% | −29.4% → +62.5% |
| 2023–24 | −1.7% → +10.3% | −1.4% → +13.3% | +34.4% → +0.3% |
| 2024–25 | −7.7% → +1.2% | −13.8% → −2.1% | −13.9% → −0.9% |
| 2025–26 | −0.6% → +3.3% | −3.0% → +3.9% | −3.7% → +9.0% |

- **Lean with a clear cause: the second half of December is weak.** BTC and ETH fell from 15 to 31 December in all five years, and the first ten days of January then rose in four of five for BTC. The mechanics are known: investors sell losing positions to realise tax losses before the year closes, funds tidy their books, and holiday trading is thin. Grayscale reported net outflows from bitcoin products in December 2025 and about $500 million of inflows on 2 January 2026 as the tax selling ended.
- **Q1 follows liquidity, not the calendar.** The two strong first quarters in the data each had a trigger: in March 2023 the Fed's bank-crisis lending undid months of tightening, and in January 2024 US spot bitcoin ETFs were approved. The weak first quarters (2022, 2025, 2026) came with tightening, shocks or a bear market. Even the popular link between bitcoin and global money supply weakened from mid-2025, which suggests that the cost of money (interest rates) now matters more than its quantity.

## 11.6 Putting the three cycles together

| Cycle | Solid | Lean | Noise | Use it for |
|---|---|---|---|---|
| Week | Weekends have half the range and about 55–60% of the volume | Weak Sundays in a bear regime | Weekday return pattern; weekend-to-Monday follow-through | Margin and order placement, not direction |
| Month | Expiry Fridays pin rather than swing | Strong first three days; weak last two for BTC | Mid-month differences | Timing adds and expecting quiet expiries |
| Year | Thin holiday liquidity at the year-end | Weak second half of December, early-January rebound | Most single-month medians | Wider buffers and wick bids in late December; watching January flows |

**Applying it in late December 2026.** The year-end window was open as this chapter was written. The second half of December had been red for BTC and ETH in each of the last five years, but this year ETH was up about 9% from 15 to 18 December after its range breakout, so the pattern was already being tested. Combining the cycles with the regime: keep the weekend buffer wide, rest wick bids in the middle of the wick zone rather than chasing, avoid adding over the holiday weeks, and treat the return of inflows in early January, not the date itself, as the signal that the year-end selling is over.

> **In one line.** The calendar changes how much liquidity there is far more than which way price goes: plan margin and order placement around weekends, expiries and the holidays, and take direction from the regime and the flows.

Sources: Binance spot daily candles, 1 Jan 2021 – 18 Dec 2026 (analysis) · Grayscale, December 2025 market commentary · Crowdfund Insider on Grayscale, early 2026 · Cointelegraph, March 2023 · Bangkok Post, spot ETF approval · BIT, global M2 decoupling
