# Chapter 28 · One bet in disguise: correlation and the reserve

A portfolio of ETH, SOL and BTC looks diversified. In a crash it is not: crypto assets tend to fall together, and the correlation is highest exactly when it hurts. On 3 December BTC fell about 13% in a day and ETH and SOL fell with it; on 5 December all three made their lows within the same hours.

## 28.1 Why it matters for a leveraged core

A common plan keeps a reserve to protect a perp: for example a spot holding of another coin that can be partly sold to add margin. But that coin falls when the perp's coin falls. In a crash the reserve shrinks at the very moment it is needed, and using it means selling one coin low to defend another that is also low.

| Reserve held as | In a −30% crypto crash | Using it |
|---|---|---|
| SOL (or any crypto) | Worth ~30% less | Means selling into the fall |
| Stablecoin (USDC) | Worth the same | Adds margin without selling anything |
| Stablecoin inside portfolio margin | Worth the same | Already counted as collateral: no transfer needed when you are away |

## 28.2 Sizing the stable part

- Work out how much margin would move liquidation below the floor (Chapter 26 has the formula: Δliq per 1,000 USDC ≈ 1,000 ÷ (N × (1 − mm))).
- Hold at least that much as stablecoin, not as another crypto asset. Example: with 23 ETH, each 1,000 USDC moves liquidation by about 44.
- Count total crypto exposure, not just the perp: perp notional plus all crypto spot. That is the real size of the bet.
- Diversification inside crypto still helps over a cycle (different assets lead at different times), but it is not crash protection.

## 28.3 How correlated, and when

![Figure 28.1. Rolling 90-day correlation of daily returns between BTC, ETH and SOL since 2021. BTC and ETH have rarely moved apart; SOL went its own way at times in 2021, 2022 and 2024, and in December 2026 all three pairs were between 0.84 and 0.88.](../images/ch28_corr.png)

*Figure 28.1. Rolling 90-day correlation of daily returns between BTC, ETH and SOL since 2021. BTC and ETH have rarely moved apart; SOL went its own way at times in 2021, 2022 and 2024, and in December 2026 all three pairs were between 0.84 and 0.88.*

Correlation runs from −1 (always opposite) to +1 (always together). Over the whole period since 2021 the daily correlation of BTC with ETH was 0.82 and of BTC with SOL 0.63, but the averages hide the pattern that matters: correlation is highest on the days that move the most.

| Daily correlation with BTC | ETH | SOL |
|---|---|---|
| On the 10% of days with the largest BTC moves | 0.91 | 0.73 |
| On all other days | 0.72 | 0.54 |

On BTC's ten worst days since 2021, BTC fell 13.1% on average, ETH 15.6% and SOL 17.5%. ETH fell on all ten and SOL on nine. Holding three coins instead of one did not reduce the damage on those days; it increased it, because the alts fell further than the leader.

## 28.4 Why everything falls together

- **Shared margin.** Traders hold several positions against one collateral pool. A loss on one forces sales of the others.
- **Shared holders.** Funds, ETFs and retail accounts that own one coin usually own the others; when they cut risk, they sell all of them.
- **Shared liquidity.** Market makers widen quotes everywhere at once, so every book thins together.
- **Shared story.** A macro shock or a crypto-wide narrative (Chapter 14) hits the whole asset class.

## 28.5 What diversification inside crypto actually does

| Portfolio | Volatility (annual, 2021–2026) | What it means |
|---|---|---|
| 100% ETH | about 77% | Baseline |
| 50% ETH, 50% SOL | about 85% | Higher, not lower: SOL is more volatile and the two are correlated |
| 50% ETH, 50% USDC | about 38% | Half the risk, as expected from holding half as much |

Mixing coins changes which one leads and which one lags over a cycle, which can help returns. It does little for risk. The only reliable way to lower crypto risk is to hold less crypto, or to hold something that does not move with it.

## 28.6 Worked example: sizing a stable reserve

A trader holds 10 ETH as a perp at 1,500 with 4,000 USDC of equity. Liquidation sits near 1,120. The aim is to be able to push liquidation down to about 900 in a crash without selling anything.

| Step | Value |
|---|---|
| Liquidation move per 1,000 USDC added (≈ 1,000 ÷ (10 × 0.98)) | about 102 |
| Move wanted | 1,120 − 900 = 220 |
| Reserve needed | about 2,200 USDC |
| Same reserve held in SOL, after a 30% crash | worth about 1,540 USDC: moves liquidation only about 157 |
| Same reserve held in USDC, after a 30% crash | still 2,200 USDC: moves liquidation about 224 |

With portfolio margin, a USDC reserve in the same account is already counted as collateral: no transfer is needed when you are away. The price is that the reserve earns only what lending pays, and that it sits on the same venue as the position.

## 28.7 A correlation checklist

1. Add up all crypto exposure: perp notional plus spot, across all accounts and wallets.
1. Assume a crash takes all of it down by the alt's beta times BTC's move, not by the average.
1. Keep the margin reserve in a stablecoin, sized with the formula above.
1. Spread venue risk: the reserve and the position on the same venue are safe from price, not from the venue.
1. Re-check the rolling correlation monthly. A coin that has decoupled for months can recouple in a single day.

## 28.8 What does not move with crypto

| Holding | Behaviour in a crypto crash | Cost of holding it |
|---|---|---|
| Dollar stablecoins | Flat, unless the issuer fails | Lending income forgone, issuer risk |
| Short-dated government bills (tokenized or not) | Flat to slightly up | Access and settlement time |
| Gold | Mixed; sometimes falls in a liquidity rush | No yield |
| Equities | Often fall with crypto in risk-off moves | Not a hedge in a crash |
| A short position on a crypto asset | Rises | Funding, margin, and it also caps the upside |

> **In one line.** In a crash, all crypto is one position: keep the safety buffer in something that does not fall with it.
