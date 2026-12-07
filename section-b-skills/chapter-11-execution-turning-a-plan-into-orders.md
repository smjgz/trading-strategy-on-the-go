# Chapter 11 · Execution: turning a plan into orders

## The four basic order types

| Order | What it does | Good for | Risk |
|---|---|---|---|
| Market | Fills now at the best price | Urgent exits | Slippage in thin or fast markets |
| Limit | Fills only at your price or better | Planned entries, take-profits | May never fill |
| Stop market | On trigger, sends a market order | Protective stops | Fills worse than trigger in a cascade |
| Stop limit | On trigger, places a limit | Controlling fill price | May not fill if price gaps through |

For protective stops use **stop market**: getting out matters more than the exact price.

## Flags that matter

- **Reduce-only** on every stop, take-profit and de-risk sell: the order can only shrink the position.
- **Post-only**: adds liquidity only (lower fees, may not fill).
- On Hyperliquid a position TP/SL applies to the whole position; for partial exits use separate reduce-only orders with a set size.

## Triggers

- Perp stops typically trigger on the **mark price** (a multi-exchange index), not the last trade. Check the exchange's docs for exact rules.
- Exchange triggers fire on a **touch**, not a candle close.

## Matching orders to the setup's timeframe

| Rule | Order solution | Trade-off |
|---|---|---|
| Entry on 1h close above 1,420 | Price alert, decide at the close | Must be available at the close |
|  | Stop-buy above ~1,425–1,430 | Fires on wicks; buys fake-outs |
| Exit on 1h close below 1,395 | Manual exit at close + hard stop further out (~1,380) | Wider worst case, no wick-outs |
| Disaster protection | Hard stop market, reduce-only (7.5 ETH below 1,295) | Can slip, but always fires |

Use a close-based stop for normal management and a hard exchange stop further out as the safety net. Never rely only on a mental stop while asleep or away.

## Slippage and liquidity

- Slippage grows with size, volatility and thin books (weekends, after the New York close).
- The 5 Dec stop below 1,512 was a stop market in a fast drop: always check the actual fill.
- Reduce it with limit orders for non-urgent trades, splitting size, and avoiding market orders right after news or during cascades.

## Scaling in and out

- Scale in across confirmations: 1h trigger, then 4h, then daily.
- Scale out: part at the first target, the rest with a raised stop. Each piece gets its own reduce-only order.

## Worked example: a breakout plan as orders

1. Entry: buy 2.5 ETH with a limit at ~1,412–1,418 (retest), or market at the close if it runs.
1. Hard stop: stop market, reduce-only, 2.5 ETH below ~1,380.
1. Close-based stop: exit manually on a 1h close below ~1,395.
1. TP1: limit, reduce-only, 1.25 ETH at ~1,440. TP2: 1.25 ETH at ~1,470.
1. Keep the disaster stop (7.5 ETH below 1,295).
1. Log it in the journal.

> **Pre-placement check:** size right, reduce-only on every exit, triggers correct, liquidation still ≥20% away after entry.
