# Core position rules

|  |  |
|---|---|
| Purpose | Long-term ETH exposure that must survive crashes. |
| Guardrail | Liquidation ≥ 20% below price and below the nearest major sweep zone. |
| De-risk | Reduce in pieces (2.5 ETH) at structural levels, reduce-only; one disaster stop below the key low (7.5 ETH below 1,295). |
| Margin | Keep a buffer before weekends and thin hours; written deposit trigger if cash is kept outside. |
| Buybacks | Whatever is the best option at the time: lower at a sweep and reclaim, or higher in stages as 1h → 4h → daily confirm. Each stage keeps the guardrail. No fixed 'buy back lower' rule. |
| Longevity first | With no spare cash, choose whatever keeps the position alive longest: stop ladder below each low; no added exposure; trim perp into strength (bounces to resistance) rather than at lows; watch funding, which slowly raises liquidation; drift the core toward near-1× over time. |
| Never | Add perp to 'buy the bottom' when it breaks the guardrail; widen stops; leave de-risk orders without reduce-only. |
