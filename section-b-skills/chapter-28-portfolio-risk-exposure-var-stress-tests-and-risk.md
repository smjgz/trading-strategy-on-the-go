# Chapter 28 · Portfolio risk: exposure, VaR, stress tests and risk profiles

Earlier chapters manage risk one position at a time: a stop, a size, a liquidation distance. This chapter looks at all positions together: how much you really hold, how the pieces move with each other, what an ordinary bad day costs, what a disaster would do, and whether the mix suits the person who owns it. The worked example is an illustrative portfolio of 10,000 USDC: 4,000 in BTC, 3,000 in ETH, 1,000 in SOL and 2,000 in USDC. One section uses a leveraged account for contrast.

## 28.1 Weights, exposure and leverage

| Term | Definition | Example portfolio |
|---|---|---|
| Weight | Position value ÷ total equity | BTC 40%, ETH 30%, SOL 10%, USDC 20% |
| Gross exposure | Sum of the absolute values of all positions ÷ equity | 80% |
| Net exposure | Longs minus shorts ÷ equity | 80% |
| Leverage | Gross exposure above 100% | None |
| Delta in BTC terms | Each position × its beta to BTC (Section 28.2) | About 0.85 × equity (ETH and SOL betas near 1.13) |

With perps the weights can add to more than 100%. A 10,000 account with a 20,000 ETH perp has a 200% ETH weight and 200% gross exposure even though no money was borrowed in the usual sense. Every measure in this chapter works with notional values, not margin.

## 28.2 Delta and beta: exposure in one currency

**Delta** is how much the portfolio gains or loses for a move in each price. For spot and perps it is simply the position's notional value: the example's 3,000 of ETH gains 30 for every +1% in ETH. Options have a delta between 0 and 1 per coin (Chapter 33), so convert them before adding them in. Add deltas across every venue and wallet: the total is the exposure, whatever the separate screens show.

**Beta** adjusts for the fact that coins do not move one for one. Over the last year ETH and SOL each moved about 1.13 times BTC's daily moves. Multiplying each delta by its beta gives a BTC-equivalent exposure: 4,000 + 3,000 × 1.14 + 1,000 × 1.13 ≈ 8,550, or about 0.85 times equity. In a leveraged account the gap matters more: 25,000 of notional on 10,000 of equity is 2.5× before beta and closer to 2.8× after it.

## 28.3 Volatility and correlation

![Figure 28.1. Left: correlation of daily returns over the year to 18 December 2026. Right: the 90-day correlation since 2021. BTC and ETH have moved together between 0.66 and 0.96; SOL was more independent in 2021 and 2023 and has tracked the others closely since 2025.](../images/ch35_corr.png)

*Figure 28.1. Left: correlation of daily returns over the year to 18 December 2026. Right: the 90-day correlation since 2021. BTC and ETH have moved together between 0.66 and 0.96; SOL was more independent in 2021 and 2023 and has tracked the others closely since 2025.*

| Last 365 days | Daily volatility | Yearly volatility | Correlation with BTC |
|---|---|---|---|
| BTC | 2.54% | 49% | 1.00 |
| ETH | 3.23% | 62% | 0.90 |
| SOL | 3.33% | 64% | 0.87 |
| USDC | about 0 | about 0 | about 0 |

Correlation measures how much two assets move together, from −1 (opposite) to +1 (in step). Over the whole period since 2021 BTC–ETH was 0.82 and BTC–SOL 0.62; over the last year they are 0.90 and 0.87. Correlations rise in sell-offs, which is when diversification is most wanted and least available. Inside crypto, holding several large coins diversifies only a little; the real diversifiers are stablecoins, cash and assets outside crypto.

## 28.4 Portfolio volatility, step by step

The volatility of a portfolio is not the sum of the volatilities of its parts. In money terms, with each position's one-day standard deviation written as s = value × daily volatility:

```
σ² = Σ sᵢ² + 2 Σ sᵢ sⱼ ρᵢⱼ
```

| Step | Calculation | Result (USDC) |
|---|---|---|
| BTC one-day s.d. | 4,000 × 2.54% | 101.6 |
| ETH one-day s.d. | 3,000 × 3.23% | 96.9 |
| SOL one-day s.d. | 1,000 × 3.33% | 33.3 |
| Own terms | 101.6² + 96.9² + 33.3² | 20,822 |
| Cross terms | 2 × (101.6×96.9×0.90 + 101.6×33.3×0.87 + 96.9×33.3×0.88) | 29,286 |
| Variance | 20,822 + 29,286 | 50,108 |
| Portfolio one-day s.d. | √50,108 | about 224 (2.24%) |
| Sum of the parts, no diversification | 101.6 + 96.9 + 33.3 | about 232 (2.32%) |

Diversification saved only 8 USDC of daily risk out of 232, because the correlations are close to 0.9. The 20% in USDC did far more: without it the same coins at full weight would carry about 25% more risk. In crypto, the amount held outside the market is the main lever on portfolio risk; the choice between coins is a second-order one.

## 28.5 Value at Risk, three ways

![Figure 28.2. The example portfolio's one-day profit and loss on each of the last 365 real days, with today's weights, and three estimates of its 99% VaR.](../images/ch35_var3.png)

*Figure 28.2. The example portfolio's one-day profit and loss on each of the last 365 real days, with today's weights, and three estimates of its 99% VaR.*

| Method | How | 95% one-day VaR | 99% one-day VaR | 99% Expected Shortfall |
|---|---|---|---|---|
| Parametric (normal) | 1.645 or 2.326 × 224 | 368 | 521 | about 597 |
| Historical, last year | 1st and 5th percentile of the 365 replayed days | 352 | 579 | 873 |
| Historical, since 2021 | Same, over 2,177 days | — | 764 | 1,004 |
| Monte Carlo, fat tails | 200,000 days from a Student-t with 4 degrees of freedom and the same covariance | 337 | 589 | 820 |

The methods agree in the middle and disagree in the tail, which is the usual pattern. The parametric 95% VaR is close to the others; the parametric 99% VaR and especially its Expected Shortfall are too low, because the normal curve has thin tails. The longer history raises the 99% VaR by about 30%, because it includes 2021 and 2022. The worst single day in the data, 19 May 2021, would have cost this portfolio about 1,780, more than three times the parametric 99% VaR.

| Adjustment | Rule | Example |
|---|---|---|
| Longer horizon | Multiply by √days (assumes independent days) | 10-day 99% VaR ≈ 521 × √10 ≈ 1,650 |
| Crisis correlations | Raise volatilities 1.5× and set correlations to 0.95 | 99% VaR ≈ 797 |
| Leverage | VaR scales with notional | A 2× version of the same mix: about 1,040 |
| Liquidity | Add half the spread and expected slippage on exit | Small for BTC and ETH; large for small coins |

## 28.6 Where the risk comes from

![Figure 28.3. The example portfolio's capital and risk shares. USDC holds 20% of the money and none of the risk; ETH holds 30% of the money and 42% of the risk.](../images/ch35_riskshare.png)

*Figure 28.3. The example portfolio's capital and risk shares. USDC holds 20% of the money and none of the risk; ETH holds 30% of the money and 42% of the risk.*

Each position's contribution to portfolio risk is its weight times its covariance with the portfolio, divided by the portfolio's volatility. The contributions add up exactly to the total, so the 99% VaR of 521 splits into BTC 230, ETH 219 and SOL 72. Two uses:

- **Spotting the real bet.** Capital weights say BTC-led portfolio; risk shares say BTC and ETH carry the same risk. A trader who thinks of ETH as a 30% position is really running 42% of the risk through it.
- **Sizing by risk instead of money.** Inverse-volatility weighting gives each coin a weight proportional to 1 ÷ its volatility: for the three coins that is about BTC 39%, ETH 31%, SOL 30% of the crypto part. Full risk parity goes further and equalises the contributions after correlation. Both lower the share of the most volatile coins and both need rebalancing as volatility changes.

## 28.7 Stress tests for a portfolio

VaR covers the ordinary bad day. A stress test asks what a named disaster would do and whether anything would be liquidated; it needs no probabilities, only honest scenarios. Chapter 27 sets out the four kinds of scenario analysis in detail. For a portfolio, run at least these on today's weights:

| Scenario | Moves (BTC / ETH / SOL) | Example portfolio | Share of equity |
|---|---|---|---|
| Worst day in the data, 19 May 2021 | −14% / −28% / −38% | −1,780 | −18% |
| Worst week for SOL, 5–12 Nov 2022 | −21% / −23% / −61% | −2,130 | −21% |
| Worst 90 days, April–July 2022 | −59% / −70% / −76% | −5,190 | −52% |
| Correlation shock: volatility ×1.5, correlations 0.95 | One-day 99% VaR | about −800 | −8% |
| Stablecoin trades at 0.90 for a week | USDC only | −200 | −2% |

- **Check liquidation in every scenario.** An unleveraged portfolio cannot be liquidated, but any perp inside it can. Find the move that liquidates each margined position (Chapter 27's reverse stress test) and compare it with the scenario table.
- **Add non-price disasters:** a venue freezing withdrawals, a stablecoin losing its peg, a wallet compromise. Ask what share of equity sits with each counterparty.
- **Simulate paths, not just end points.** A leveraged position can be liquidated at the bottom of a path that ends higher.

## 28.8 Rebalancing

| Method | Rule | Strength | Weakness |
|---|---|---|---|
| Calendar | Back to target weights every month or quarter | Simple, predictable | Trades even when nothing has moved much |
| Bands | Rebalance when a weight drifts more than, say, 5 points from target | Trades only when needed | Needs monitoring |
| Volatility target | Scale the crypto part so portfolio volatility stays near a target | Steady risk | Sells after falls in volatile markets |
| Cash-flow | Use deposits and withdrawals to correct drift | No extra trading cost | Slow |

Rebalancing to fixed weights sells what has risen and buys what has fallen. It helps in ranges and hurts in long trends. Its main job is not return but control: it stops a portfolio from drifting into a risk level its owner never chose.

## 28.9 Risk profiling

Before deciding weights, decide whose risk it is. Financial advisers separate three things, and the portfolio should follow the lowest of the first two:

| Part | Question | Measured by |
|---|---|---|
| Risk capacity | How much loss can the person's finances absorb? | Horizon, income stability, emergency savings, debts, money needed soon |
| Risk tolerance | How much loss can the person live with without changing course? | Past behaviour in drawdowns, honest answers to loss questions |
| Risk need | How much risk is needed to reach the goal? | Required return for the goal and timeline |

| Question | Low score (1) | High score (3) |
|---|---|---|
| When will you need this money? | Within 2 years | Not for 7 years or more |
| How stable is your income? | Irregular or at risk | Stable, with savings of 6 months or more |
| What share of your wealth is this? | More than half | Less than 10% |
| What did you do in your last 30% loss? | Sold most of it | Held or added to plan |
| Which worst year could you accept? | −10% | −50% or more |
| How do you react to checking prices on a bad day? | Lose sleep | Barely notice |

Add the scores: 6–9 suggests a cautious profile, 10–13 balanced, 14–16 growth and 17–18 aggressive. If the capacity questions (the first three) score lower than the tolerance questions, use the profile implied by capacity: courage does not pay the rent. Revisit the profile after any large life change and after any drawdown in which the person broke their own rules.

## 28.10 Four profiles tested since 2021

![Figure 28.4. Four illustrative mixes of BTC, ETH, SOL and USDC rebalanced monthly from January 2021, with no yield on USDC and no costs. The deeper the line, the more nerve the profile requires.](../images/ch35_profiles.png)

*Figure 28.4. Four illustrative mixes of BTC, ETH, SOL and USDC rebalanced monthly from January 2021, with no yield on USDC and no costs. The deeper the line, the more nerve the profile requires.*

| Profile | Mix (BTC / ETH / SOL / USDC) | Yearly return | Volatility | Worst drawdown | Worst calendar year | 99% daily VaR | Sharpe |
|---|---|---|---|---|---|---|---|
| Cautious | 15 / 5 / 0 / 80 | 5.2% | 12% | −22% | −16% | 1.8% | 0.46 |
| Balanced | 30 / 15 / 5 / 50 | 16.9% | 31% | −50% | −40% | 4.6% | 0.64 |
| Growth | 40 / 25 / 10 / 25 | 24.4% | 48% | −68% | −58% | 7.2% | 0.68 |
| Aggressive | 35 / 35 / 30 / 0 | 41.9% | 71% | −84% | −78% | 10.2% | 0.84 |

Read the table from the drawdown column, not the return column. The aggressive mix's return comes largely from SOL's rise from under 2 USD in early 2021, which will not repeat from today's starting point. What will repeat is the pattern: each step up in crypto share raised the worst drawdown by roughly 15 to 30 points. A practical rule of thumb from these numbers is that the worst drawdown of a crypto mix is about 80% of its crypto share: a person who can sit through −30% should hold about 35–40% in crypto, unleveraged.

## 28.11 Limits that turn numbers into rules

Profile limits keep a portfolio inside its risk profile (Section 28.9):

| Limit | Cautious | Balanced | Growth | Aggressive |
|---|---|---|---|---|
| Crypto share of equity | ≤ 25% | ≤ 50% | ≤ 75% | ≤ 100% |
| Largest single coin | ≤ 15% | ≤ 30% | ≤ 40% | ≤ 50% |
| Small coins (outside the top 10) | 0% | ≤ 5% | ≤ 10% | ≤ 20% |
| Gross leverage | None | None | ≤ 1.5× | ≤ 2×, with margin rules (Chapter 30) |
| One-day 99% VaR | ≤ 3% of equity | ≤ 6% | ≤ 9% | ≤ 12% |
| Drawdown that triggers a review | −10% | −25% | −35% | −50% |

An account that uses leverage needs a second set, tied to the stress tests:

| Limit | Example value | Action when breached |
|---|---|---|
| One-day 99% VaR | ≤ 15% of equity | Reduce the largest delta |
| Crash-week stress loss | ≤ 35% of equity | Reduce size or add stable margin |
| Liquidation in the cascade scenario | None | Move liquidation below the scenario low |
| Largest single venue | ≤ 50% of equity | Spread custody |
| Single coin, beta-adjusted | ≤ 1× equity | Trim or hedge |

## 28.12 A weekly and monthly risk routine

Weekly, in about fifteen minutes:

1. List every position on every venue and add up delta, then beta-adjusted delta.
1. Update volatilities and recompute VaR and Expected Shortfall.
1. Run the stress table and check liquidation in each scenario.
1. Compare with the limits; act on any breach before thin hours.
1. Write the numbers in the journal so their trend is visible.

Monthly, add:

1. **Update volatilities and correlations** from the last 90 and 365 days; note any big change.
1. **Compute the risk contribution** of each position and compare it with its capital weight.
1. **Run the full scenario set** of Chapter 27, including the reverse stress test.
1. **Compare with the profile limits** and rebalance anything outside its band.
1. **Re-score the risk profile** after any large life change or any drawdown in which a rule was broken.

## 28.13 A weekly risk sheet for a leveraged account, filled in

| Item | Value | Limit | Status |
|---|---|---|---|
| Total crypto exposure (perp notional + spot) | 25,000 USDC on 10,000 equity | ≤ 3× equity | 2.5× · OK |
| BTC-equivalent exposure (beta-adjusted) | about 27,500 USDC | — | For information |
| Liquidation buffer | 38% | ≥ 25% at weekends | OK |
| One-day 95% VaR (historical) | about 1,650 USDC | ≤ 25% of equity | OK |
| Stress: −30% crypto in one day | Ladder fires; equity about −50% | No liquidation | OK, but uncomfortable |
| Stable reserve | 0 USDC outside the account | ≥ one stress loss in reserve | Short: plan for the next inflow |

The numbers are an example. The habit is to write the same six lines every week, so a change in any of them is visible before it becomes an emergency.

> **In one line.** Know your real exposure in one number, let correlation tell you how much diversification you really have, use VaR for the ordinary bad day and stress tests for the disaster, and let a profile set by the lower of capacity and tolerance decide how much of all this to hold.
