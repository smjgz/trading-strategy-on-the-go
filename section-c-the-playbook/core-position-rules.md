# Core position rules

|  |  |
|---|---|
| Purpose | Long-term ETH exposure that must survive crashes. |
| Guardrail | Liquidation ≥ 20% below price and below the nearest major sweep zone. |
| De-risk | Crash stops only, under real structure and outside wick range (from 14 Dec: 5 ETH each at 1,253 / 1,193 / 1,107 / 1,031, with a 5 ETH core never stopped). Between the range and the first crash stop, a manual rule: a 4h close below the zone with BTC confirming, then sell the retest from below. In de-risk mode, sell into rejection wicks at resistance. No large stop under a tested low (Cases 1, 4, 5). |
| Rebuild | Toward 40 ETH without new cash: each piece only when its margin is earned or the price has risen; rotation profits and rising prices fund the room (Case 5). |
| Margin | Keep a buffer before weekends and thin hours; written deposit trigger if cash is kept outside. |
| Buybacks | Each layer is re-entered on a daily close back above its stop level, on the first pullback wick that holds (~4% above the stop), with a tight stop under the wick. Merge into the core when leverage including it is ≤ 3× and the ladder chain passes. No waiting for a leverage ceiling. |
| Cost per cycle | Known in advance: Σ layer size × (re-entry − stop) + slippage + funding. About 650 USDC for today's ladder. Recompute whenever a layer is added. |
| Never | Add perp to 'buy the bottom' when it breaks the guardrail; widen stops; leave de-risk orders without reduce-only. |
