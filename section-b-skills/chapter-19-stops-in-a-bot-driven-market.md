# Chapter 19 · Stops in a bot-driven market

A fair question came up on 8 December: with bots and AI trading around the clock, are stop-loss and take-profit levels still meaningful, or has the market become too chaotic for them? The short answer is that levels matter as much as ever, but the textbook placement of a stop, just under a swing low or a round number, has become a target. The market is not more random. It is faster, and better at punishing predictable orders.

## 19.1 What changed

- **Orders pool at obvious levels.** Stops under swing lows, take-profits at round numbers and liquidation clusters sit in the same places. Algorithms push price into those pools to fill size, then let it snap back.
- **On-chain perps are transparent.** On Hyperliquid, positions and liquidation prices are public, so clusters are visible to everyone, bots included.
- **Wicks are faster and deeper.** A cascade that once took hours now takes minutes, and the overshoot past a level is larger before it reverses.

One week of ETH showed all three. On 5 December the stops clustered near 1,285 were hit about an hour before the 1,242.66 low, a 3.4% overshoot of the level that then reversed. On 7 December price came within a few dollars of a stop at 1,405. On 8 December it dipped to 1,422.95, just under the 1,425 shelf, and reclaimed it within the hour.

| Date | Level | Sweep | Overshoot | Then |
|---|---|---|---|---|
| 5 Dec | ~1,285 (third test of the low) | 1,242.66 | ~3.4% | Reversed; rebounded above 1,450 within days |
| 7 Dec | ~1,405 (swing low) | a few dollars above | ~0% | Bounced |
| 8 Dec | 1,425 shelf | 1,422.95 | ~0.2% | Reclaimed within the hour |

## 19.2 What still holds

- Daily and weekly structure reflects real capital and positioning. Bots trade the noise around levels; they do not remove the levels.
- When you are away from the screen, a hard stop is the only thing between the position and liquidation. The answer is better placement, not no stops.

## 19.3 Six placement rules

| Rule | Why |
|---|---|
| Decide on closes, not touches | A wick through a level is often a hunt; a 1h or daily close beyond it means more |
| Hard stops go beyond the sweep zone | Below the wick plus a buffer (about the level's recent overshoot), never right at the level |
| Be the buyer after the sweep | The reclaim after a hunt is where the stops have already been taken |
| Reduce in steps | Several smaller stops at different levels are harder to hunt than one large one |
| Take profit ahead of the crowd | Take-profits cluster at round numbers and obvious resistance |
| Size so a wider stop still fits | A stop that survives the noise is wider, so the position is smaller |

A practical buffer: look at how far the last two or three sweeps of that kind of level overshot, and place the stop beyond the larger one. For ETH this week, a tested daily low overshot by about 3–4%, an intraday shelf by well under 1%.

## 19.4 Stops on a breakout retest

A breakout retest is one of the cleanest entries, and the stop is where it usually goes wrong. ETH in the week of 10 December shows the pattern. After the Fed decision BTC broke 48,750 and ETH ran to a 1,542 wick, then pulled back to retest the breakout area. Three stop placements for a buyer of that retest give three different outcomes.

| Stop placed under | Example level | What happened |
|---|---|---|
| The first pullback low | ~1,455 (under ~1,466) | Swept the same afternoon when BTC slipped back under 48,750 |
| The shelf the breakout came from | ~1,418 (under 1,423–1,440) | Survived a news wick to 1,457.6; swept two days later at 1,410.55 |
| The whole known sweep zone, with buffer | ~1,380 (under 1,401–1,425) | Never reached; price recovered to ~1,470 |

> **Rule.** On a retest after a breakout, put the stop under the zone the breakout came from, and if a wider sweep zone is already known, under that zone. If the stop makes the risk too large, use a smaller size; do not move the stop up.

## 19.5 Wicks on both sides

The same evening, around 22:30 JST, a single high-volume candle swept both ends of the range: BTC 48,812 to about 47,800, ETH 1,494 to 1,457.6, SOL 60.83 to 59.50. It then closed back in the middle. A candle with long wicks above and below usually has one root cause: liquidity vanishes for a moment while orders are stacked on both sides.

| Cause | What happens | Tell-tale sign |
|---|---|---|
| Scheduled news | Market makers pull quotes before the release; market orders run through a thin book, then algorithms fade the move or the second read reverses it | Lands on the release minute (US data at 08:30 New York = 22:30 JST in winter) |
| Stop and liquidation clusters | Stops above the range high and below the range low turn into market orders when hit; once a cluster is used up there is no fuel and price snaps back | Wick tips just past obvious levels such as 48,750 |
| Headline misreads | Fast algorithms trade the first keyword; slower readers decide it means the opposite | Spike one way within seconds, reversal within minutes |
| Thin hours, large orders | One big market order sweeps several levels; arbitrage pulls price back in line with other venues | Wick much longer on one exchange than on others |
| Options and funding | Dealers hedge in both directions around large strikes near expiry, pinning price | Near expiry times; price returns to a round strike |

How to read it. Wicks on both sides with a close in the middle mean indecision with both sides' liquidity cleared: the range is still in force. The following candles carry the information, because the move after a two-sided sweep has fewer opposing orders in its way. On 10 December the lows were higher than the afternoon's (ETH 1,457.6 against 1,449, BTC about 47,800 against 47,481), which is mildly constructive, while BTC was again rejected at 48,750, which kept the ceiling in place.

- Keep hard stops outside the zone a news candle can reach; 16.4 is the example.
- Do not enter in the minute of a release. The first move is often the false one.
- Wait for a close after the spike before judging direction.

## 19.6 Sweep or breakdown: the count

Every break of a watched ETH level from 4 to 12 December, classified afterwards. The sample is small and picked in hindsight, so read the ratio as rough (Chapter 24).

| # | Date | Level broken | Low | Then | Type |
|---|---|---|---|---|---|
| 1 | 4–5 Dec | 1,540 / 1,512 | 1,322 | kept falling ~12% | Breakdown |
| 2 | 5 Dec | 1,310–1,322 (third test) | 1,242.66 | above 1,450 within days | Sweep (deep, 3.4%) |
| 3 | 6 Dec | 1,423 retest | 1,407.75 | held | Sweep |
| 4 | 7 Dec | 1,446 retest | 1,437.26 | bounced | Sweep |
| 5 | 8–9 Dec | 1,412 / 1,405 | ~1,406 | bounced to 1,542 | Sweep |
| 6 | 8 Dec | 1,425 shelf | 1,422.95 | reclaimed within the hour | Sweep |
| 7 | 10 Dec | 1,466 pullback low | 1,449 | bounced to 1,494 | Sweep |
| 8 | 10 Dec | news candle | 1,457.6 | closed mid-range | Sweep |
| 9 | 11 Dec | 1,449 low | 1,435.28 | bounced | Sweep |
| 10 | 12 Dec | 1,423 shelf | 1,410.55 | back to 1,447 | Sweep |

About nine sweeps to one breakdown. The break-even arithmetic follows. A near stop that gets swept costs roughly the gap between its fill and the buy-back, say 50 points. Nine sweeps cost about 450 points, so the stop must save at least 450 points in the one real breakdown to pay for itself. This cycle's breakdown ran about 270 points (1,512 to 1,242), and a manual sell on the retest would have caught most of that anyway. Near stops lost in this regime.

| Stop distance | Sweeps that reach it | Breakdowns that reach it | Verdict |
|---|---|---|---|
| Near (1–3%) | most | most | About 9:1, negative: remove or widen |
| Medium (5–10%) | only the deepest | medium ones | Closer to even |
| Far (15–30%) | almost none | only crashes (500–1,000+ points) | Few false fires, large savings: keep |

Two caveats keep this honest. A range after capitulation is mostly sweeps; a trending decline is mostly breakdowns, where the ratio can be 50:50 or worse. And a breakdown that reaches liquidation is not 270 points: it ends the position. That is the job of the far stops.

## 19.7 Telling them apart live

| Sweep | Breakdown |
|---|---|
| Long wick, closes back above the level within 1–4 hours | Closes below the level on the 1h and 4h |
| Volume spike that fades fast | Volume keeps rising on the way down |
| Open interest drops (forced closes), funding resets | Open interest steady or rising (new shorts) |
| BTC reclaims its level too | BTC closes below its key level and retests it from below |
| Overshoot within the usual band | Overshoot well beyond the band |

## 19.8 The stop formula

1. **Find the whole zone, not the nearest low.** For example 1,401–1,425, not 1,423.
1. **Stop = zone low minus the overshoot buffer.** Intraday shelf: 1.5%. Tested daily low: 4%. Weekends, nights and news: add half again, because thin books make sweeps cheaper to push deeper.
1. **Avoid obvious numbers.** Not just under a round number, not level minus 5.
1. **Size = risk budget ÷ (entry − stop).** A wider stop means a smaller piece, never a bigger risk.
1. **Better still, enter inside the zone.** A resting bid near the zone low puts the wide stop close to the entry. On 12 December a bid at 1,415 with a stop at 1,380 would have filled at the low and survived the sweep.

Sweeps have a depth limit. Pushing price through a level costs the sweeper money: they sell into the bids below and risk real sellers joining in. A sweep goes as deep as the pool of stops and stops where the harvest ends. That is why the overshoot bands were so stable this week, and why a stop clearly beyond the band is reached only by a real move.

## 19.9 The old habit and the new

| Old habit | Why it gets hunted | What replaces it |
|---|---|---|
| Stop a few dollars under the obvious level | Everyone's stop sits in the same pool | Stop beyond the whole sweep band, or none |
| Price-only levels | Ignores where stops and liquidations cluster (public on Hyperliquid) | Map the liquidity, stay out of it |
| Stop-market fires on a touch | Sells at the worst tick of a wick | Decide on closes; tick-based exits only at crash distance |
| Tight stops on core pieces | Core risk is size and margin, not a trade stop | Margin buffer and a far crash ladder |
| Sell on the break of a low | Sells into the hunters' harvest | Sell the retest from below, or sell into up-sweeps |

A stop at the bottom of a wick is as bad an exit as liquidation: both act on a single tick. The aim is never to be forced out by a tick, only by a close.

## 19.10 Visible stops in a thin market, and what to use instead

In thin crypto markets the large, fast players do not need to guess where stops are. On a fully on-chain exchange such as Hyperliquid, every position, liquidation price and trigger order can be read by anyone, and explorers display them. The biggest visible stop of all is a trader's own liquidation price.

Whether a given sweep is deliberate hunting or simple harvesting matters less than it seems. A large buyer needs sellers; a cluster of stops is a block of forced sellers at a known price. Either way, a resting stop at an obvious level becomes the liquidity someone else trades against, and it fills near the low that then reverses. In a market like this the classic stop-loss tends to hand money to the side that is better placed.

| Instead of… | Use… | Why it resists a sweep |
|---|---|---|
| A stop just under a low | A size small enough to need no near stop (crash-only stops, power curve: Chapter 43) | Nothing close to sweep |
| A tick-triggered stop | An exit on a candle close: daily for core positions, 4-hour plus a failed retest for trades | A wick cannot trigger a close |
| A visible resting trigger | A private exit bot on your own machine that watches closes and only then sends a market order (agent key, no withdrawal rights) | Nothing sits on the book to be read |
| Being the stop | Being the bid: resting buys 1–3% under obvious lows, resting sells above obvious highs (Chapter 20) | You become the liquidity and are paid for it |
| A stop as insurance | A bought put option (Chapter 30) | It sets the maximum loss with no trigger to sweep |
| A liquidation price close by | A wide margin buffer (20% or more) | The largest visible stop stays out of reach |

A caution: closes can be faked too. In the December 2026 second leg a four-hour close confirmed a breakdown that turned out to be one more sweep of a triple-tested low (Case 6). The stronger filter is a close below the level followed by a failed retest from below. It gives up some price on real breakdowns, but at roughly nine sweeps to one breakdown that is a cost worth paying.

Combined, the idea is simple: take near stops off short-term trades, size those trades so their only stop is beyond the daily overshoot band, let a private rule handle close-based exits, and keep the only visible orders as resting bids and offers, the orders that are paid when a sweep happens.

## 19.11 Who moves price in a range, and when that stops

Is a ranging market simply bot-driven and focused on stop hunting? Mostly yes, with one change of words: in a range, price is driven by liquidity, and stop orders are the easiest liquidity there is. Whether a given move is deliberate hunting depends on intent, which nobody can see from a chart. For trading, the behaviour is what counts, and the behaviour is the same either way.

- **Nobody is in control.** In a trend, buyers or sellers with a view set the direction. In a range neither side commits, so most of the volume comes from market makers and short-term algorithms whose job is to trade around levels, not to hold a view.
- **Stops are resting market orders.** A cluster of stops under an obvious low is volume that is certain to fill. An algorithm that needs to fill a large order, or that simply earns from volatility, is drawn to those clusters, whether or not anyone sets out to target them.
- **Liquidations feed themselves.** On an on-chain exchange every liquidation price is public. When price reaches a cluster, forced selling pushes it further, which reaches the next cluster, until the pool runs out and price snaps back. That cascade is the long wick.
- **The signs are recognisable.** Wicks on both sides within one day, volume spiking at the extremes rather than building through the move, funding near zero (no crowded side is being punished), and quick recoveries after each sweep.

ETH on 20 and 21 December 2026 showed all four: a run to 1,583 and a fall to 1,508 inside one day, the heaviest volume right at both turns, funding of about +0.003% and repeated recoveries of 20–30 points within hours. BTC in the same days showed the limit of the explanation: it closed a day back below the 46,483 level it had broken out of, and stayed under the week's 47,880 high. That was weak demand, not a sweep, and it is what an alt rally without BTC usually runs into (Chapter 12).

|  | Range | Trend |
|---|---|---|
| Who sets the price | Market makers and short-term algorithms around levels | Buyers or sellers with a view and size |
| What a resting stop is | Liquidity for someone else's fill | Usually just an exit |
| A break of a level | Mostly sweeps; roughly nine to one in the December 2026 count (19.6) | Mostly real; the ratio can be even or worse |
| What pays | Resting bids under lows and sells over highs | Holding with the trend; adding on retests |
| What gets punished | Near stops and chasing breaks | Fading the move and catching falling prices |

- **Not every move is a hunt.** Flows and macro still move markets. When a sweep turns into a close beyond the level, and the retest from the other side fails, it is no longer a sweep.
- **Ranges end.** The range is the regime in which stop hunting dominates. When a trend starts, the same tactics are run over: resting bids keep filling all the way down, and resting sells cap a rally that does not come back. Chapter 10 sets out how to tell the regimes apart.

1. **Judge levels on daily closes, not wicks.** A rule such as 'exit if a day closes below 1,480' cannot be triggered by a tick.
1. **Do not put stops where everyone does:** just under obvious lows or round numbers.
1. **Rest bids inside the zone where those stops are triggered.** A bid at 1,490, below the obvious 1,500 and a 1,508 low, sits where a sweep would hand it the fill.
1. **Size for the depth of the wick.** When daily swings run about 5%, keep the liquidation buffer several times that, so a sweep cannot reach the largest stop of all.

In a range, assume every obvious level will be tested, and let a daily close tell a sweep from a break.

> **In one line.** Treat a level as a zone, decide on closes, keep hard stops outside the zone, and let other people's stops be the liquidity you buy from.
