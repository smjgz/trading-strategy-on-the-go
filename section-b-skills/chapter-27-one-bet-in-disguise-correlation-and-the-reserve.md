# Chapter 27 · One bet in disguise: correlation and the reserve

A portfolio of ETH, SOL and BTC looks diversified. In a crash it is not: crypto assets tend to fall together, and the correlation is highest exactly when it hurts. On 3 December BTC fell about 13% in a day and ETH and SOL fell with it; on 5 December all three made their lows within the same hours.

## 27.1 Why it matters for a leveraged core

A common plan keeps a reserve to protect a perp: for example a spot holding of another coin that can be partly sold to add margin. But that coin falls when the perp's coin falls. In a crash the reserve shrinks at the very moment it is needed, and using it means selling one coin low to defend another that is also low.

| Reserve held as | In a −30% crypto crash | Using it |
|---|---|---|
| SOL (or any crypto) | Worth ~30% less | Means selling into the fall |
| Stablecoin (USDC) | Worth the same | Adds margin without selling anything |
| Stablecoin inside portfolio margin | Worth the same | Already counted as collateral: no transfer needed when you are away |

## 27.2 Sizing the stable part

- Work out how much margin would move liquidation below the floor (Chapter 25 has the formula: Δliq per 1,000 USDC ≈ 1,000 ÷ (N × (1 − mm))).
- Hold at least that much as stablecoin, not as another crypto asset. Example: with 23 ETH, each 1,000 USDC moves liquidation by about 44.
- Count total crypto exposure, not just the perp: perp notional plus all crypto spot. That is the real size of the bet.
- Diversification inside crypto still helps over a cycle (different assets lead at different times), but it is not crash protection.

> **In one line.** In a crash, all crypto is one position: keep the safety buffer in something that does not fall with it.
