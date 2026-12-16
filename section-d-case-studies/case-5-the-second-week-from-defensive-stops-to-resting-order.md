# Case 5 · The second week: from defensive stops to resting orders

The week of 8–14 December 2026 tested the plan from Case 4 and changed how the core is protected. The market lesson is general (Chapters 16 and 17); this case is the personal record of what it cost and what changed.

## Refilling the 7.5 ETH

The plan was to rebuild the 7.5 ETH sold at 1,285 in three 2.5 ETH pieces, each a linked bracket with a stop under structure. The first two filled on 8–9 December at 1,440 and 1,408. The third took two tries and failed both.

| Piece | Entry | Stop | Outcome |
|---|---|---|---|
| P1 | 1,440 | 1,375 | Filled 8 Dec; held |
| P2 | 1,408 | 1,365 | Filled 9 Dec; held |
| P3, try 1 | 1,478 (post-Fed retest) | 1,455 (under the first pullback low) | Swept the same afternoon, −$58 |
| P3, try 2 | 1,460 | 1,418 (under the breakout shelf) | Survived a news wick; swept on 12 Dec at 04:00 (low 1,410.55), −$105 |

Both stops sat inside zones that sweeps had already reached. The second was the better placement, but a wider sweep zone (1,401–1,425) had been named the day before, and the stop belonged under that.

## Every loss and its profit version

Measured against holding with no stops, the stops of the first two weeks cost about 1,100 USDC. Figures are hindsight estimates.

| What was done | Result | Profit version |
|---|---|---|
| 7.5 ETH disaster stop at 1,285 on the third test of the low (5 Dec) | −$1,215 vs holding | Laddered bids at 1,270 / 1,250 with margin deposited earlier; de-risk only on a 4h close below and a failed retest |
| Stop at 1,512 in the real breakdown (5 Dec) | +$162 (worked) | Sell the retest from below, at ~1,530–1,540 |
| Tactical stops at 1,433, 1,412, 1,446, 1,455 | about −$56 | Each sweep low was the buy point: resting bids 0.6–1.2% under each level |
| P3 bought breakout retests, stopped at 1,455 and 1,418 | −$163 | Bid inside the overshoot band (1,406–1,414), stop ~1,380 |
| Reduce-only sells at 1,540–1,585 into strength (4 Dec) | best orders of the cycle | Keep, and make it the standard |
| Post-Fed spike to 1,542 (10 Dec), no order there | missed | Resting sell ~1,535, rebought at the sweeps: ~+$200–300 per 2.5 ETH |
| Margin deposits after the danger (5 Dec) | buffer restored late | Pre-fund the margin for every resting bid |

## The weekend exception

On Friday 11 December, with 27.5 ETH and liquidation 23.7% below price, the 25% weekend rule called for about 500 USDC of extra margin. The decision was to accept the gap, on the view that the quantum narrative was exhausted and ETH was showing relative strength, with written triggers to deposit if ETH lost 1,435 or stayed below about 1,487 by Friday evening. The P3 stop then fired in the 04:00 sweep, which cut the position to 25 ETH and left the buffer at about 25%. At the worst moment, as the 1,418 stop fired with 27.5 ETH, the buffer was about 21%; at the 1,410.55 low, with 25 ETH, about 23%. Reviewed on Monday: the exception worked, for a stated reason with triggers, and it stays an exception (Chapter 33.3).

## The stop reset

After the count showed nine sweeps for one breakdown, every stop within wick range was removed. The old ladder (1,375 / 1,365 refill stops, then 1,220 / 1,085 / 960) became four equal crash stops under real structure, and the zone between the range and the first stop was left to a manual close-based rule.

| Crash stop | Size | Under | Buffer above liquidation when it fires |
|---|---|---|---|
| 1,253 | 5 | 1,310–1,322 cycle-low shelf minus ~4% | ~16% |
| 1,193 | 5 | 1,242.66 capitulation low minus 4% | ~16% |
| 1,107 | 5 | Chain step above the Nov 2022 low (~1,074) | ~14% |
| 1,031 | 5 | Nov 2022 low minus 4% | ~16% |

After all four the 5 ETH core would have liquidation near 729, below the 2022 low of about 880.

## Rebuilding toward 40 ETH without new cash

- With no new money, margin is the only fuel. At ETH ~1,450 and the 25% rule, about 384 USDC of profit makes room for 1 ETH; the first two weeks' stop costs removed roughly 3 ETH of room.
- On the power-curve path (30 ETH at 1,540, 35 at ~1,700) 40 ETH fits at about 1,750 without deposits; every 1,000 USDC earned or lost moves that price by about 40.
- The R1 add at 1,540 needs about 320 USDC more margin to meet the 25% rule: the first rotation profits fund it.
- The order of operations is sell first: at the margin limit, a reduce-only sell above the range creates room; a bid that fills first breaks the rule.

## The order set after the reset

As it stood on 14 December, the day the hourly watch was set up.

| Order | Size | Price | Note |
|---|---|---|---|
| Sell (reduce) | 1.25 | 1,502 | just above the 1,497.51 sweep high and 1,500 |
| Sell (reduce) | 1.25 | 1,520 | deeper part of the band |
| Bid (bracket) | 1.0 | 1,404 | under the 1,410.55 low, stop 1,352 |
| Bid (bracket) | 1.0 | 1,397 | under 1,400, stop 1,352 |
| Crash stops | 5 each | 1,253 / 1,193 / 1,107 / 1,031 | survival only |

An hourly read-only price watch sends a phone alert when any of these levels is likely touched, and its levels are updated after every order change.

## What changed

- Near stops on core pieces: removed. Crash stops only, under real structure.
- Refills and rotation: resting bids where sweeps end, resting sells where up-sweeps end.
- Breakdowns: handled by a close-based manual rule, selling the retest from below.
- Exceptions: written, triggered and reviewed.
