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

## 20.4 Stops on a breakout retest

On 10 December the third refill piece taught a sharp version of rule two. After the Fed decision, BTC broke 48,750 and ETH ran to a 1,542 wick. The first refill try bought the retest at 1,478 with a stop at 1,455, just under the first intraday pullback low near 1,466. When BTC slipped back under 48,750, ETH dipped through that minor low and took the stop for about $58. That low was a small intraday shelf, and such shelves get swept by well under 1%.

The second try bought 1,460 with the stop at 1,418, under the 1,423–1,440 shelf that the breakout had started from. The same evening a news candle wicked ETH down to 1,457.6. The old 1,455 stop would have been taken again by less than $3. The new one was never close.

| Try | Entry | Stop placed under | Stop | Outcome |
|---|---|---|---|---|
| 1 | 1,478 | First pullback low (~1,466) | 1,455 | Swept, −$58 |
| 2 | 1,460 | Zone the breakout came from (1,423–1,440) | 1,418 | Held through a 1,457.6 wick |

> **Rule.** On a retest after a breakout, put the stop under the zone the breakout came from, not under the first pullback low. If that stop makes the risk too large, use a smaller size; do not move the stop up.

## 20.5 Wicks on both sides

The same evening, around 22:30 JST, a single high-volume candle swept both ends of the range: BTC 48,812 to about 47,800, ETH 1,494 to 1,457.6, SOL 60.83 to 59.50. It then closed back in the middle. A candle with long wicks above and below usually has one root cause: liquidity vanishes for a moment while orders are stacked on both sides.

| Cause | What happens | Tell-tale sign |
|---|---|---|
| Scheduled news | Market makers pull quotes before the release; market orders run through a thin book, then algorithms fade the move or the second read reverses it | Lands on the release minute (US data at 08:30 New York = 22:30 JST in winter) |
| Stop and liquidation clusters | Stops above the range high and below the range low turn into market orders when hit; once a cluster is used up there is no fuel and price snaps back | Wick tips just past obvious levels such as 48,750 |
| Headline misreads | Fast algorithms trade the first keyword; slower readers decide it means the opposite | Spike one way within seconds, reversal within minutes |
| Thin hours, large orders | One big market order sweeps several levels; arbitrage pulls price back in line with other venues | Wick much longer on one exchange than on others |
| Options and funding | Dealers hedge in both directions around large strikes near expiry, pinning price | Near expiry times; price returns to a round strike |

How to read it. Wicks on both sides with a close in the middle mean indecision with both sides' liquidity cleared: the range is still in force. The following candles carry the information, because the move after a two-sided sweep has fewer opposing orders in its way. On 10 December the lows were higher than the afternoon's (ETH 1,457.6 against 1,449, BTC about 47,800 against 47,481), which is mildly constructive, while BTC was again rejected at 48,750, which kept the ceiling in place.

- Keep hard stops outside the zone a news candle can reach; 20.4 is the example.
- Do not enter in the minute of a release. The first move is often the false one.
- Wait for a close after the spike before judging direction.

> **In one line.** Treat a level as a zone, decide on closes, keep hard stops outside the zone, and let other people's stops be the liquidity you buy from.
