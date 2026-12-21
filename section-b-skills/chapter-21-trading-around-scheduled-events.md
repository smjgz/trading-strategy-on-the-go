# Chapter 21 · Trading around scheduled events

Some volatility is on the calendar: central-bank decisions (FOMC), inflation prints (CPI, PCE), jobs data, big ETF or regulatory deadlines. Around them, liquidity thins, spreads widen and price often wicks **both** ways before choosing a direction. The edge is not predicting the number; it is arranging the position so the event cannot hurt it badly, then reading the reaction.

## 21.1 Priced in vs surprise

- Markets move on the gap between the result and what was expected, not on the result itself. A 95%-priced hike is barely news; the forward guidance ("more to come" vs "one and done") is the real event.
- "Sell the rumour, buy the news": a market that fell into an event on fear often bounces after it, even on a bad result, because the selling was done in advance. The reverse also happens.
- Crypto reacts in minutes, but the first move is often wrong. The 1h and 4h closes after the event carry the information.

## 21.2 The event timeline

| Window | What usually happens | What to do |
|---|---|---|
| 24–48h before | Positioning, drift, fading volume | Check leverage, liquidation distance and stop ladder; set alerts |
| 2h before → release | Thin books, false starts | No new entries; no moving stops closer |
| First 5–30 minutes | Spike, then often a reversal; stop hunts both sides | Do nothing by hand; let pre-placed orders work |
| 1h–4h after | Direction emerges on volume | Read the closes: acceptance vs rejection, with BTC first (Chapter 12) |
| Next day | Follow-through or full reversal | Act on the plan only after a clean close |

## 21.3 Pre-event checklist

1. Liquidation at least ~25% away, and outside the zone a 5–8% wick could reach.
1. Stop ladder in place, reduce-only, each layer ≥20% above the liquidation it protects; total stops = position minus core.
1. Accept that stop-markets can fill below the trigger in a spike: read liquidation estimates as approximate.
1. No limit buys parked inside the likely wick zone "to catch a bargain": that is adding risk at the worst moment.
1. Price alerts above and below the key levels, so the morning review starts from facts.
1. If the release is at night in your time zone, decide everything before sleeping: the orders are the plan.

## 21.4 Worked example: a Fed decision inside a drawdown

The Fed decision of 9 December 2026. A quarter-point hike is almost fully priced; the market will trade the guidance for 2027. For a leveraged long of 20 ETH at ~1,395 (leverage ~3.1×, liquidation ~976, ~30% away), a stop ladder placed far below price already covers a deep wick automatically. Nothing should be added before the event; adds wait for a confirmed trend and a leverage below 2.5× regardless. Morning after: read BTC's 4h close first, then ETH against 1,365 and 1,425.

## 21.5 The calendar, in Singapore time

| Event | When | Singapore time (US winter / summer) | Why it matters |
|---|---|---|---|
| US inflation (CPI, PCE) | Monthly, 08:30 New York | 21:30 / 20:30 | Moves rate expectations within seconds |
| US jobs report | First Friday, 08:30 New York | 21:30 / 20:30 (Friday) | Same, and lands before a weekend |
| Fed decision and press conference | Eight times a year, 14:00 New York | 03:00 / 02:00 (next day) | Guidance moves more than the decision |
| Bank of Japan, ECB | Several times a year | Midday / evening | Can move the dollar and carry trades |
| Crypto options expiry | Fridays, 08:00 UTC; largest at month and quarter end | 16:00 | Pinning toward large strikes beforehand |
| Token unlocks, upgrades, ETF deadlines | Announced in advance | Varies | Coin-specific supply or demand shocks |

## 21.6 How big a move to expect

Options markets publish an estimate. The price of an at-the-money straddle (a call plus a put at the current price) that expires just after the event is roughly the move the market expects. If ETH is at 1,500 and the straddle costs 60, the expected move is about ±4%, to 1,440 or 1,560. Without options data, use the history: the average absolute move on the last six releases of the same kind.

| Expected move | Reasonable assumption for the worst wick | Check |
|---|---|---|
| ±2% | About 4–5% | No stop or liquidation within 5% of price |
| ±4% | About 8–10% | No stop within 10%; liquidation at least 25% away |
| ±6% or more | About 12–15% | Reduce leverage before the event, not after |

The rule of thumb of about twice the expected move for the wick comes from the thin books around a release: the first minutes overshoot, then settle nearer the expected range.

## 21.7 Three reaction patterns

| Pattern | First 30 minutes | First 4 hours | How to read it |
|---|---|---|---|
| Spike and fade | Sharp move one way | Full retrace, close back in the range | The surprise was priced in or misread; the range holds |
| Trend day | Move one way | Extends on rising volume, no retrace | A real repricing; follow on the retest, never against it |
| Whipsaw | Spikes both ways | Closes near the start | Stops cleared on both sides; the next close decides |

The 4-hour close after the release usually separates the three. That is why the timeline above says to do nothing by hand in the first half hour.

## 21.8 Sizing around an event: a worked example

A trader holds 10 ETH long at 1,500 with 4,000 USDC of equity. Liquidation sits near 1,120, about 25% away. The straddle implies ±4%, so the event wick could reach about 8–10%, to around 1,350–1,380.

- The nearest crash stop is at 1,300, about 13% below: outside the wick zone. No change.
- A resting bid at 1,470 would fill inside the wick zone. Keep it only if the position is still safe after it fills: with 11 ETH, liquidation would rise to roughly 1,160, still about 21% below 1,470.
- A tight trading stop at 1,460 sits inside the zone: move it beyond 1,350 or replace it with a close-based exit after the event.

## 21.9 After the event: a short checklist

1. Read BTC's 1-hour and 4-hour closes first (Chapter 12).
1. Classify the reaction: spike and fade, trend day or whipsaw.
1. Check what filled overnight, and re-size any stop to the position that now exists (Chapter 18).
1. Only then decide on new trades, from the card, on a close.

## 21.10 A release night, hour by hour

| Singapore time | What to do |
|---|---|
| 18:00 | Read the expected move; check buffers, ladders and the order list |
| 20:00 | Cancel any entry that would need a decision after it fills |
| 21:30 (release) | Nothing by hand |
| 22:00 | Note the first move, the wick sizes and what filled |
| 00:00 | Read the first 4-hour close after the release; classify the reaction |
| 08:00 next day | Read the daily close; act only on the plan's close rules |

Two hours of preparation and two short checks are enough. The release itself is the one time in the cycle when doing nothing is almost always correct.

> **Rule of thumb.** Before an event, only make changes that reduce risk. After it, act only on closes, never on the first spike.
