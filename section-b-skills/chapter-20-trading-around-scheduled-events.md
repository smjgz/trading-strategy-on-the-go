# Chapter 20 · Trading around scheduled events

Some volatility is on the calendar: central-bank decisions (FOMC), inflation prints (CPI, PCE), jobs data, big ETF or regulatory deadlines. Around them, liquidity thins, spreads widen and price often wicks **both** ways before choosing a direction. The edge is not predicting the number; it is arranging the position so the event cannot hurt it badly, then reading the reaction.

## Priced in vs surprise

- Markets move on the gap between the result and what was expected, not on the result itself. A 95%-priced hike is barely news; the forward guidance ("more to come" vs "one and done") is the real event.
- "Sell the rumour, buy the news": a market that fell into an event on fear often bounces after it, even on a bad result, because the selling was done in advance. The reverse also happens.
- Crypto reacts in minutes, but the first move is often wrong. The 1h and 4h closes after the event carry the information.

## The event timeline

| Window | What usually happens | What to do |
|---|---|---|
| 24–48h before | Positioning, drift, fading volume | Check leverage, liquidation distance and stop ladder; set alerts |
| 2h before → release | Thin books, false starts | No new entries; no moving stops closer |
| First 5–30 minutes | Spike, then often a reversal; stop hunts both sides | Do nothing by hand; let pre-placed orders work |
| 1h–4h after | Direction emerges on volume | Read the closes: acceptance vs rejection, with BTC first (Chapter 11) |
| Next day | Follow-through or full reversal | Act on the plan only after a clean close |

## Pre-event checklist

1. Liquidation at least ~25% away, and outside the zone a 5–8% wick could reach.
1. Stop ladder in place, reduce-only, each layer ≥20% above the liquidation it protects; total stops = position minus core.
1. Accept that stop-markets can fill below the trigger in a spike: read liquidation estimates as approximate.
1. No limit buys parked inside the likely wick zone "to catch a bargain": that is adding risk at the worst moment.
1. Price alerts above and below the key levels, so the morning review starts from facts.
1. If the release is at night in your time zone, decide everything before sleeping: the orders are the plan.

## Worked example: a Fed decision inside a drawdown

The Fed decision of 9 December 2026. A quarter-point hike is almost fully priced; the market will trade the guidance for 2027. For a leveraged long of 20 ETH at ~1,395 (leverage ~3.1×, liquidation ~976, ~30% away), a stop ladder placed far below price already covers a deep wick automatically. Nothing should be added before the event; adds wait for a confirmed trend and a leverage below 2.5× regardless. Morning after: read BTC's 4h close first, then ETH against 1,365 and 1,425.

> **Rule of thumb.** Before an event, only make changes that reduce risk. After it, act only on closes, never on the first spike.
