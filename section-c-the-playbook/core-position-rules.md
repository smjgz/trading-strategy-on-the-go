# Core position rules

|  |  |
|---|---|
| Purpose | Long-term ETH exposure that must survive crashes. |
| Guardrail | Liquidation ≥ 20% below price and below the nearest major sweep zone. |
| De-risk | A staircase of ~5 ETH layers, each with a reduce-only stop below a daily swing low (currently 1,220 / 1,085 / 960 with a 5.5 ETH core). In de-risk mode, sell layers into rejection wicks at resistance. No single large disaster stop under a tested low (Case 1, Case 4). |
| Margin | Keep a buffer before weekends and thin hours; written deposit trigger if cash is kept outside. |
| Buybacks | Each layer is re-entered on a daily close back above its stop level, on the first pullback wick that holds (~4% above the stop), with a tight stop under the wick. Merge into the core when leverage including it is ≤ 3× and the ladder chain passes. No waiting for a leverage ceiling. |
| Cost per cycle | Known in advance: Σ layer size × (re-entry − stop) + slippage + funding. About 650 USDC for today's ladder. Recompute whenever a layer is added. |
| Never | Add perp to 'buy the bottom' when it breaks the guardrail; widen stops; leave de-risk orders without reduce-only. |
