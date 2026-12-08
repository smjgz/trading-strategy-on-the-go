# Appendix A · Formulas and checklists

| Formula | Use |
|---|---|
| size = risk ÷ \|entry − stop\| | Position size from a structural stop |
| R = P&L ÷ 1R | Result in units of risk |
| expectancy = W·avgWin − L·avgLoss | Is the setup worth trading? |
| liq ≈ (N·p − E) ÷ (N·(1 − mm)) | Perp liquidation estimate (mm ≈ 2%) |
| Δliq per 1,000 USDC margin ≈ 1,000 ÷ (N·(1 − mm)) | 27.5 ETH: ~37 per 1,000 USDC |
| avg size on the way down × (price − floor) < equity | Equity budget to the floor (hard rule 7) |
| cost per cycle ≈ Σ layer size × (re-entry − stop) + slippage + funding | The fixed price of the staircase (~650 USDC now) |
| curve N = N_0(p/p_0)^k: leverage → k + 1 on the way up | Power-curve sizing; survives if starting leverage < k + 1 |
| chop cost of a grid ≈ ½·k·notional·σ² per year | Why levels belong at structure, not on a uniform grid |

## Pre-trade checklist

1. One line per timeframe (W / D / 4h / 1h). With-trend or counter-trend?
1. Trigger defined on the setup's timeframe (wait for the close).
1. Invalidation from structure; stop beyond it with a buffer.
1. Size from risk budget; liquidation still ≥20% away.
1. Targets at the next higher-timeframe levels; planned R:R ≥ 2.
1. Logged in the journal before entry.
