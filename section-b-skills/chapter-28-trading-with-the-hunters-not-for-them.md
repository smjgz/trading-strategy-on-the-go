# Chapter 28 · Trading with the hunters, not for them

Most orders in the first two weeks of December were defensive, and almost all of them ended as a cost. A stop sold during the sweep, at the worst price, exactly when the hunters needed sellers. This chapter turns the same market moves into income: resting orders where the sweeps end, a core that stays still, and a flexible part that trades the range in both directions.

## 28.1 Every loss and its profit version

Figures are hindsight estimates, so read them as direction, not exact profit and loss.

| What we did | Result | Profit version |
|---|---|---|
| 7.5 ETH disaster stop at 1,285 on the third test of the low (5 Dec) | −$1,215 vs holding | Third test = classic sweep spot: laddered bids at 1,270 / 1,250 with margin deposited earlier; de-risk only on a 4h close below and a failed retest |
| Stop at 1,512 in the real breakdown (5 Dec) | +$162 (worked) | Sell the retest from below, at ~1,530–1,540, higher than the stop |
| Tactical stops at 1,433, 1,412, 1,446, 1,455 | about −$56 | Each sweep low was the buy point: resting bids 0.6–1.2% under each level |
| Refill P3 bought breakout retests, stopped at 1,455 and 1,418 | −$163 | Bid inside the overshoot band (1,406–1,414), stop ~1,380 |
| Reduce-only sells at 1,540–1,585 into strength (4 Dec) | best orders of the cycle | Keep, and make it the standard |
| Post-Fed spike to 1,542 (10 Dec), no order there | missed | Resting sell ~1,535, rebought at the 1,449 / 1,410 sweeps: ~+$200–300 per 2.5 ETH |
| News candle (10 Dec), 1,494 high and 1,457.6 low | stood aside | Resting orders on both range edges before the release fill both wicks |
| Margin deposits after the danger (5 Dec) | buffer restored late | Pre-fund the margin for every resting bid |

## 28.2 The hunted side

- **Longs are the usual target.** In ranges, in downtrends and in uptrend pullbacks the crowd leans long, so the large pools of stops and liquidations sit below the lows. Short squeezes come in bursts, mostly after negative funding.
- **Up-sweeps are shallower.** On 13 December ETH swept its 1,494 high by only 0.23% (to 1,497.51) before reversing, against 0.9% under the 1,423 shelf the day before. Sell ladders start closer to the high than bid ladders start below the low.
- **Crypto falls faster than it rises.** Rallies climb in steps; sell-offs cascade. A structural long should assume its own side is the hunted side and plan the stops for that.

## 28.3 The order set

| Order | Placement | Earns from |
|---|---|---|
| Resting bid | Laddered across the sweep band below an obvious low; margin room must already exist | Long stops being flushed |
| Resting sell (reduce-only) | Laddered just above an obvious high and round number | Short stops and breakout chasers |
| Crash stops | Only at survival distance, under real structure | Insurance against the irreversible |
| Breakdown exit (manual) | After a 4h close below the zone with BTC confirming, sell the retest from below | A better price than any stop |

A resting limit also pays the maker fee; a stop-market pays the taker fee plus slippage in a thin book. Even the costs move in your favour. Ladder the bids and sells across the band rather than at its deepest point, so an ordinary sweep fills part and a deep one fills all.

## 28.4 Accumulating rotation toward 40 ETH

With no new cash, margin is the only fuel. At ETH about 1,450 and the 25% rule, about $384 of profit makes room for one more ETH; every $100 lost removes about 0.26 ETH of room. The first week's stop costs, about $1,100, wiped out roughly 3 ETH of room. Every cost pushes the price at which 40 ETH fits higher; every gain lowers it.

1. **Sell first.** At the margin limit a buy cannot come first. A reduce-only sell above the range high needs no margin and improves the buffer when it fills.
1. **Rebuy at the sweep.** After the sell fills, bids laddered under the range low. One 2.5 ETH round trip across an 85-point range earns about $210, roughly half an ETH of new room.
1. **Keep part of each piece.** Buy 2.5 at the low, sell half at the top: +1.25 ETH kept and about $100 banked per cycle.
1. **Let price do most of the work.** On the power-curve path (30 ETH at 1,540, 35 at ~1,700) 40 ETH fits at about 1,750 with no new money. Every $1,000 earned or lost moves that price by about $40.

## 28.5 Rules and honest risks

- **Range only.** A daily close outside the range ends rotation in that direction: a breakout means buy back at once; a breakdown means breakdown mode.
- **A filled bid is a better price, not a win.** In a real breakdown it fills and keeps going, so it still needs a stop beyond the zone.
- **A missed fill costs nothing.** On 12 December the bids missed by $13.55; on 13 December the 1,507 sell missed by $9.50 and was moved to 1,502. Calibrate, do not chase.
- **Margin first.** A bid that fills at the low adds leverage at the thinnest buffer. Check the liquidation distance at the fill price, not at today's price.
- **Offline rule.** Before sleep or a flight: liquidation 25% or more away and the crash stops in place. Resting bids and sells may stay on; they are the orders that work while you sleep.

## 28.6 The order set on 14 December

| Order | Size | Price | Note |
|---|---|---|---|
| Sell (reduce) | 1.25 | 1,502 | just above the 1,497.51 sweep high and 1,500 |
| Sell (reduce) | 1.25 | 1,520 | deeper part of the band |
| Bid (bracket) | 1.0 | 1,404 | under the 1,410.55 low, stop 1,352 |
| Bid (bracket) | 1.0 | 1,397 | under 1,400, stop 1,352 |
| Crash stop | 5 | 1,253 | 1,310–1,322 cycle-low shelf −4% |
| Crash stop | 5 | 1,193 | 1,242.66 capitulation low −4% |
| Crash stop | 5 | 1,107 | chain step above the Nov 2022 low (~1,074) |
| Crash stop | 5 | 1,031 | Nov 2022 low −4% |

With 25 ETH and liquidation at 1,082, every crash stop fires 14–16% above liquidation as the layers go, and the 5 ETH core left at the end has liquidation near 729, below the 2022 low of about 880. Between 1,397 and 1,253 there are no stops on purpose: the manual close-based rule covers that zone.

> **In one line.** Sit where the sweeps end: bids under the lows, sells over the highs, crash stops far away, and nothing in wick range.
