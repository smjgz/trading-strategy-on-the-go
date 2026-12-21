# Chapter 17 · Execution: turning a plan into orders

## 17.1 The four basic order types

| Order | What it does | Good for | Risk |
|---|---|---|---|
| Market | Fills now at the best price | Urgent exits | Slippage in thin or fast markets |
| Limit | Fills only at your price or better | Planned entries, take-profits | May never fill |
| Stop market | On trigger, sends a market order | Protective stops | Fills worse than trigger in a cascade |
| Stop limit | On trigger, places a limit | Controlling fill price | May not fill if price gaps through |

For protective stops use **stop market**: getting out matters more than the exact price.

## 17.2 Flags that matter

- **Reduce-only** on every stop, take-profit and de-risk sell: the order can only shrink the position.
- **Post-only**: adds liquidity only (lower fees, may not fill).
- On Hyperliquid a position TP/SL applies to the whole position; for partial exits use separate reduce-only orders with a set size.

## 17.3 Triggers

- Perp stops typically trigger on the **mark price** (a multi-exchange index), not the last trade. Check the exchange's docs for exact rules.
- Exchange triggers fire on a **touch**, not a candle close.

## 17.4 Matching orders to the setup's timeframe

| Rule | Order solution | Trade-off |
|---|---|---|
| Entry on 1h close above 1,420 | Price alert, decide at the close | Must be available at the close |
|  | Stop-buy above ~1,425–1,430 | Fires on wicks; buys fake-outs |
| Exit on 1h close below 1,395 | Manual exit at close + hard stop further out (~1,380) | Wider worst case, no wick-outs |
| Disaster protection | Hard stop market, reduce-only (7.5 ETH below 1,295) | Can slip, but always fires |

Use a close-based stop for normal management and a hard exchange stop further out as the safety net. Never rely only on a mental stop while asleep or away.

## 17.5 Slippage and liquidity

- Slippage grows with size, volatility and thin books (weekends, after the New York close).
- The 5 Dec stop below 1,512 was a stop market in a fast drop: always check the actual fill.
- Reduce it with limit orders for non-urgent trades, splitting size, and avoiding market orders right after news or during cascades.

## 17.6 Scaling in and out

- Scale in across confirmations: 1h trigger, then 4h, then daily.
- Scale out: part at the first target, the rest with a raised stop. Each piece gets its own reduce-only order.

## 17.7 Worked example: a breakout plan as orders

1. Entry: buy 2.5 ETH with a limit at ~1,412–1,418 (retest), or market at the close if it runs.
1. Hard stop: stop market, reduce-only, 2.5 ETH below ~1,380.
1. Close-based stop: exit manually on a 1h close below ~1,395.
1. TP1: limit, reduce-only, 1.25 ETH at ~1,440. TP2: 1.25 ETH at ~1,470.
1. Keep the disaster stop (7.5 ETH below 1,295).
1. Log it in the journal.

## 17.8 Time in force

| Setting | Meaning | Use |
|---|---|---|
| Good till cancelled (GTC) | Rests until filled or cancelled | Planned entries, resting bids and sells |
| Immediate or cancel (IOC) | Fills what it can now; the rest is cancelled | Taking liquidity without leaving an order behind |
| Add liquidity only (ALO, post-only) | Rejected if it would fill immediately | Guarantees the maker fee; avoids crossing by mistake |
| Fill or kill (FOK) | All or nothing, now | Rare for private traders; not offered everywhere |

## 17.9 Orders that work over time

| Order | What it does | When it helps | Watch out for |
|---|---|---|---|
| TWAP | Splits a large order into small slices over a set time | Size that would move a thin book; building or cutting a core | The price can move away during the run |
| Scale order | Spreads limit orders evenly across a price range | Laddering into a sweep zone | Each slice must meet the minimum order value |
| Bracket (entry, stop, target) | Exits are created only when the entry fills | Any trade with a defined plan | Edits can break the link (Chapter 19) |
| Trailing stop | The stop follows price at a set distance | Protecting a trend trade | A tight trail gets swept in a range |

## 17.10 Maker or taker: a decision table

| Situation | Order | Why |
|---|---|---|
| Planned entry at a level | Resting limit (post-only) | Price matters more than certainty |
| Breakout confirmed on a close | Limit at the retest, small market order only if it runs | Avoids buying the top tick of the breakout candle |
| Take-profit | Resting limit, reduce-only | Paid as maker; fills into the move |
| Survival exit | Stop market, reduce-only | Certainty matters more than price |
| Leaving after news has turned a trade wrong | Market, or IOC limit a little through the price | Waiting usually costs more than the spread |

## 17.11 Measuring execution

Record the decision price, the moment you decided to trade, next to the actual average fill. The gap, called implementation shortfall, is the true cost of execution: spread, fees, slippage and the move while you waited.

| Trade | Decision price | Average fill | Shortfall | Cause |
|---|---|---|---|---|
| Market buy after a breakout close | 1,420.0 | 1,423.8 | +3.8 (0.27%) | Thin book after the candle closed |
| Limit buy at the retest | 1,415.0 | 1,415.0 | 0 | Filled as maker |
| Stop market in a cascade | 1,380.0 | 1,371.5 | −8.5 (0.62%) | Triggered into a thin book |

A column for shortfall in the journal turns execution from a feeling into a number. After twenty trades it shows which habits cost most.

## 17.12 Partial fills

- A resting order may fill in pieces over hours. Treat each piece as a position of its own size: the stop and the targets must match what has filled, not what was ordered.
- Decide in advance what happens to the unfilled rest: leave it, move it, or cancel it at a set time.
- If a partial fill leaves a position too small to be worth managing, close it or complete it; do not let it drift.

## 17.13 Order sets for three common plans

| Plan | Entry orders | Exit orders | Safety |
|---|---|---|---|
| Range buy at support | Two or three resting bids across the sweep zone (post-only) | Reduce-only sells at mid-range and below the range high | Hard stop beyond the whole zone; close-based exit below it |
| Breakout retest | Resting bids from the breakout level down to about 1.5% below | Reduce-only sells at the measured move; trail the rest | Hard stop below the zone the breakout came from |
| Core add along a power curve | A limit at the planned step, or a TWAP if size is large | None; the core is managed by the leverage loop | Re-check liquidation at the fill price; crash ladder |

Writing the full set before placing the first order is the point. If an exit cannot be written down, the entry is not ready.

> **Pre-placement check:** size right, reduce-only on every exit, triggers correct, liquidation still ≥20% away after entry.
