# Chapter 20 · Stops in a bot-driven market

A fair question came up on 8 December: with bots and AI trading around the clock, are stop-loss and take-profit levels still meaningful, or has the market become too chaotic for them? The short answer is that levels matter as much as ever, but the textbook placement of a stop, just under a swing low or a round number, has become a target. The market is not more random. It is faster, and better at punishing predictable orders.

## 20.1 What changed

- **Orders pool at obvious levels.** Stops under swing lows, take-profits at round numbers and liquidation clusters sit in the same places. Algorithms push price into those pools to fill size, then let it snap back.
- **On-chain perps are transparent.** On Hyperliquid, positions and liquidation prices are public, so clusters are visible to everyone, bots included.
- **Wicks are faster and deeper.** A cascade that once took hours now takes minutes, and the overshoot past a level is larger before it reverses.

One week of ETH showed all three. On 5 December a large stop near 1,285 was filled about an hour before the 1,242.66 low, a 3.4% overshoot of the level that then reversed. On 7 December price came within a few dollars of a stop at 1,405. On 8 December it dipped to 1,422.95, just under the 1,425 shelf, and reclaimed it within the hour.

| Date | Level | Sweep | Overshoot | Then |
|---|---|---|---|---|
| 5 Dec | ~1,285 (third test of the low) | 1,242.66 | ~3.4% | Reversed; rebounded above 1,450 within days |
| 7 Dec | ~1,405 (trade stop) | a few dollars above | ~0% | Bounced |
| 8 Dec | 1,425 shelf | 1,422.95 | ~0.2% | Reclaimed within the hour |

## 20.2 What still holds

- Daily and weekly structure reflects real capital and positioning. Bots trade the noise around levels; they do not remove the levels.
- When you are away from the screen, a hard stop is the only thing between the position and liquidation. The answer is better placement, not no stops.

## 20.3 Six placement rules

| Rule | Why | In this book's plan |
|---|---|---|
| Decide on closes, not touches | A wick through a level is often a hunt; a 1h or daily close beyond it means more | R1 and P1 wait for closes; D1 uses a daily close |
| Hard stops go beyond the sweep zone | Below the wick plus a buffer (about the level's recent overshoot), never right at the level | Core ladder at 1,220 / 1,085 / 960; refill stops below 1,385 |
| Be the buyer after the sweep | The reclaim after a hunt is where the stops have already been taken | Card 1; refill limit at 1,408 below the shelf |
| Reduce in steps | Several smaller stops at different levels are harder to hunt than one large one | Ladder layers of ~5 ETH; refills of 2.5 |
| Take profit ahead of the crowd | Take-profits cluster at round numbers and obvious resistance | Trim just below 1,500 / 1,540 rather than at them |
| Size so a wider stop still fits | A stop that survives the noise is wider, so the position is smaller | Equity budget, hard rule 7 |

A practical buffer: look at how far the last two or three sweeps of that kind of level overshot, and place the stop beyond the larger one. For ETH this week, a tested daily low overshot by about 3–4%, an intraday shelf by well under 1%.

> **In one line.** Treat a level as a zone, decide on closes, keep hard stops outside the zone, and let other people's stops be the liquidity you buy from.
