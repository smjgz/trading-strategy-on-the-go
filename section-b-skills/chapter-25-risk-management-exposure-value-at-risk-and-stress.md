# Chapter 25 · Risk management: exposure, Value at Risk and stress tests

Earlier chapters manage risk one position at a time: a stop, a size, a liquidation distance. This chapter looks at the whole book of positions at once: how much you really hold, what an ordinary bad day costs, and what a disaster would do. The example portfolio is generic, chosen to make the arithmetic visible.

| Example portfolio (equity 10,000 USDC) | Holding | Value (USDC) |
|---|---|---|
| ETH perp, long | 5 ETH at 1,450 | 7,250 |
| SOL spot | 60 SOL at 58 | 3,480 |
| BTC spot | 0.05 BTC at 47,700 | 2,385 |
| Total exposure |  | 13,115 (1.3× equity) |

## 25.1 Delta: exposure in one currency

- **Delta** is how much the portfolio gains or loses for a move in the price. For spot and perps it is simply the position's value: 7,250 USDC of ETH gains 72.50 for every +1% in ETH.
- **Add up deltas across venues**: spot in a wallet, perps on an exchange, coins held elsewhere. The example holds 13,115 USDC of crypto delta on 10,000 of equity, whatever the separate screens show.
- **Options have a delta between 0 and 1 per coin** (Chapter 30), so an option position must be converted before it is added in.

## 25.2 Beta: not all deltas are equal

Coins do not move one for one. Measured against BTC, ETH has typically moved about 1.2 times as much and SOL about 1.5 times (illustrative, they change over time). Multiplying each delta by its beta gives a BTC-equivalent exposure: 7,250 × 1.2 + 3,480 × 1.5 + 2,385 × 1.0 ≈ 16,300 USDC. The portfolio behaves like 1.6× equity in BTC, not 1.3×.

## 25.3 Volatility and correlation

- Typical daily volatility in a normal period: BTC about 3%, ETH about 4%, SOL about 5.5%.
- Correlations between the three are usually 0.8 to 0.9, and in a crash they move toward 1 (Chapter 28).
- Portfolio volatility = √(sum over pairs of value × value × vol × vol × correlation). For the example it is about 525 USDC a day, or about 5% of equity.

## 25.4 Value at Risk and Expected Shortfall

**Value at Risk (VaR)** answers: on a normal bad day, how much could I lose? A one-day 99% VaR of 1,225 USDC means a loss larger than that should happen on about one day in a hundred. **Expected Shortfall (ES)** answers the better question: when that bad day does come, how much do I lose on average?

| Method | How | Strength | Weakness |
|---|---|---|---|
| Parametric | VaR ≈ 1.65 × σ (95%) or 2.33 × σ (99%) | Fast, needs only vols and correlations | Assumes a normal bell curve |
| Historical | Replay the portfolio through the last 1–3 years of real daily moves | Includes real crashes | Only knows the past it saw |
| Monte Carlo | Simulate thousands of days with chosen distributions | Can add fat tails and stress | Only as good as its assumptions |

![Figure 25.1. One-day profit and loss of the example portfolio: a normal model against a fat-tailed one with the same volatility. The tails, not the middle, are where crypto differs.](../images/risk_var.png)

*Figure 25.1. One-day profit and loss of the example portfolio: a normal model against a fat-tailed one with the same volatility. The tails, not the middle, are where crypto differs.*

| Example portfolio, one day | Normal model | Fat-tailed model |
|---|---|---|
| 95% VaR | ~865 | ~720 |
| 99% VaR | ~1,225 | ~1,390 |
| 99% Expected Shortfall | ~1,400 | ~2,150 |
| Chance of losing more than 2,000 in a day | about 1 in 13,000 | about 1 in 280 |

The lesson is in the last two rows. A normal model says a 2,000 loss is practically impossible; a fat-tailed model, which is closer to how crypto behaves, says it happens about once a year. In a crisis volatility also rises and correlations move toward 1: with vols 1.5 times higher and correlation 0.95, the normal 99% VaR alone becomes about 1,900. Use VaR for the ordinary bad day and something else for the disaster.

## 25.5 Stress tests and disaster simulation

A stress test asks a concrete question: if this happened, what would I lose, and would anything be liquidated? Unlike VaR it needs no probabilities, only honest scenarios.

| Scenario | ETH | SOL | BTC | Example loss | Share of equity |
|---|---|---|---|---|---|
| Ordinary bad day | −10% | −10% | −10% | −1,310 | −13% |
| A crash week like Dec 2026 | −21% | −25% | −18% | −2,820 | −28% |
| Liquidation cascade | −30% | −40% | −25% | −4,160 | −42% |
| Bear market like 2022 | −75% | −90% | −70% | −10,240 | more than all equity |
| Single-coin event | 0% | −40% | 0% | −1,390 | −14% |

- **Check liquidation in every scenario.** In the example the ETH perp sits in its own account with about 4,135 USDC of margin, so it is liquidated only if ETH falls about 56%: it survives every scenario except the 2022 bear market, where it must be reduced on the way down.
- **Add non-price disasters:** a venue freezing withdrawals, a stablecoin losing its peg, a wallet compromise. Ask what share of equity sits with each counterparty.
- **Simulate paths, not just end points.** A leveraged position can be liquidated at the bottom of a path that ends higher. Monte Carlo paths with fat tails show how often the low point crosses the liquidation level.

## 25.6 Limits that turn numbers into rules

| Limit | Example value | Action when breached |
|---|---|---|
| One-day 99% VaR | ≤ 15% of equity | Reduce the largest delta |
| Crash-week stress loss | ≤ 35% of equity | Reduce size or add stable margin |
| Liquidation in the cascade scenario | None | Move liquidation below the scenario low |
| Largest single venue | ≤ 50% of equity | Spread custody |
| Single coin, beta-adjusted | ≤ 1× equity | Trim or hedge |

## 25.7 A weekly risk routine

1. List every position on every venue and add up delta, then beta-adjusted delta.
1. Update volatilities and recompute VaR and Expected Shortfall.
1. Run the stress table and check liquidation in each scenario.
1. Compare with the limits; act on any breach before thin hours.
1. Write the numbers in the journal so their trend is visible.

## 25.8 A weekly risk sheet, filled in

| Item | Value | Limit | Status |
|---|---|---|---|
| Total crypto exposure (perp notional + spot) | 25,000 USDC on 10,000 equity | ≤ 3× equity | 2.5× · OK |
| BTC-equivalent exposure (beta-adjusted) | about 27,500 USDC | — | For information |
| Liquidation buffer | 38% | ≥ 25% at weekends | OK |
| One-day 95% VaR (historical) | about 1,650 USDC | ≤ 25% of equity | OK |
| Stress: −30% crypto in one day | Ladder fires; equity about −50% | No liquidation | OK, but uncomfortable |
| Stable reserve | 0 USDC outside the account | ≥ one stress loss in reserve | Short: plan for the next inflow |

The numbers are an example. The habit is to write the same six lines every week, so a change in any of them is visible before it becomes an emergency.

> **In one line.** Know your real exposure in one number, use VaR for ordinary bad days and stress tests for disasters, and set limits that force action before the market does.
