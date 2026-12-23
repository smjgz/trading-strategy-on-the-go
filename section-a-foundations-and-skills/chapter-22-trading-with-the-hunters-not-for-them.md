# Chapter 22 · Trading with the hunters, not for them

Most protective orders that retail traders place are defensive, and in a range most of them end as a cost. A stop a few dollars under an obvious low sells during the sweep, at the worst price, exactly when the hunters need sellers. This chapter turns the same market moves into income: resting orders where the sweeps end, a core holding that stays still, and a flexible part that trades the range in both directions. Case 5 in Section C shows one trader's version, with real numbers.

## 22.1 The idea

| Defensive habit | What it does in a sweep | Offensive version |
|---|---|---|
| Stop just under the low | Sells at the bottom of the wick | Resting bid inside the sweep band, stop beyond the whole zone |
| Sell when a low breaks | Sells into the hunters' harvest | Sell the retest from below after a confirmed close |
| Chase the reclaim | Buys after the cheap prices are gone | The resting bid was already filled during the wick |
| No orders above the high | Misses the up-sweep entirely | Resting reduce-only sells just above the high and round number |
| Thin hours as danger only | Stops get hunted at 04:00 | Resting orders fill best in thin hours |

## 22.2 The hunted side

- **Longs are the usual target.** In ranges, in downtrends and in uptrend pullbacks the crowd leans long, so the large pools of stops and liquidations sit below the lows. Short squeezes happen, but in bursts, mostly after a stretch of negative funding.
- **Up-sweeps tend to be shallower.** In mid-December 2026 ETH swept a 1,494 high by only about 0.2% before reversing, while sweeps under shelves the same week ran about 0.6–1.2%. Sell ladders start closer to the high than bid ladders start below the low.
- **Crypto falls faster than it rises.** Rallies climb in steps; sell-offs cascade, because forced selling feeds itself. A trader who is structurally long should assume their own side is the hunted side and plan stops for that.

## 22.3 The order set

| Order | Placement | Earns from |
|---|---|---|
| Resting bid | Laddered across the sweep band below an obvious low; margin room must already exist | Long stops being flushed |
| Resting sell (reduce-only) | Laddered just above an obvious high and round number | Short stops and breakout chasers |
| Crash stops | Only at survival distance, under real structure | Insurance against the irreversible |
| Breakdown exit (manual) | After a 4h close below the zone with BTC confirming, sell the retest from below | A better price than any stop |

A resting limit also pays the maker fee, while a stop-market pays the taker fee plus slippage in a thin book. Ladder bids and sells across the band rather than placing everything at its deepest point, so an ordinary sweep fills part of the order and a deep one fills all of it.

## 22.4 Trading around a core holding

A long-term holder can split the position in two: a core that stays still and a flexible part that rotates inside the range. Sell part of the flex at the top, buy it back at the bottom, and keep part of each rebuy if the aim is to grow the holding. In a range each round trip earns money; the cost of a cycle becomes income instead.

- **Sell first when margin is tight.** A reduce-only sell above the range needs no margin and improves the buffer when it fills. A bid that fills first adds leverage at the lowest price, when the buffer is thinnest.
- **Know what a dollar of profit buys.** With a margin rule of 'liquidation at least 25% below price', each additional unit needs roughly 0.27 × price of extra equity. At ETH 1,450 that is about 380 USDC of profit per ETH of new room; every loss removes room at the same rate.
- **Let price do most of the work.** Profits on a held position are margin for the next piece, so a rising market grows the room much faster than rotation can. Rotation lowers the price at which a target size fits; it does not replace the trend.

## 22.5 Rules and honest risks

- **Range only.** A daily close outside the range ends rotation in that direction: a breakout means buy back at once; a breakdown means breakdown mode.
- **A filled bid is a better price, not a win.** In a real breakdown it fills and keeps going, so it still needs a stop beyond the zone.
- **A missed fill costs nothing.** Bids and sells that miss by a few dollars are a calibration signal. Adjust the band from evidence; do not chase.
- **Check margin at the fill price,** not at today's price.
- **Offline rule.** Before sleep or a flight: a liquidation buffer of 25% or more and crash stops in place. Resting bids and sells may stay on; they are the orders that work while you sleep.

## 22.6 How deep sweeps go

![Figure 22.1. ETH daily candles in 2025 and 2026: how far each day's low reached below the candle's body. Half of all days wicked at least 1.2% below the body, one in four at least 2%, one in ten at least 3%, and about one in thirty more than 5%.](../images/ch20_wicks.png)

*Figure 22.1. ETH daily candles in 2025 and 2026: how far each day's low reached below the candle's body. Half of all days wicked at least 1.2% below the body, one in four at least 2%, one in ten at least 3%, and about one in thirty more than 5%.*

A ladder is only as good as its depths. The daily lower wick is a rough but honest measure of how far a typical intraday flush reaches before buyers return. On ETH in 2025 and 2026, the median day wicked 1.2% below its body, the 75th percentile 2.0%, the 90th 3.0% and the 97th 5.1%. Wicks under an obvious level tend to be at the deeper end, because that is where the stops are.

| Bid depth below an obvious low | Days a wick reaches it (all days) | Role in a ladder |
|---|---|---|
| About 1% | About half | Small first piece; fills often, gains little |
| About 2% | About one in four | Main piece |
| About 3% | About one in ten | Largest piece; best price, rarest fill |
| 5% and beyond | About one in thirty | Not a bid: this is where the stop belongs |

## 22.7 Worked example: a three-step bid ladder

ETH has an obvious low at 1,500 (a round number and a recent swing). The plan is to add 2.25 ETH if a sweep comes, with a stop beyond the whole zone and an exit decided on closes.

| Order | Price | Depth | Size | Fills when |
|---|---|---|---|---|
| Bid 1 | 1,488 | −0.8% | 0.50 ETH | Most sweeps of 1,500 |
| Bid 2 | 1,470 | −2.0% | 0.75 ETH | A normal sweep |
| Bid 3 | 1,455 | −3.0% | 1.00 ETH | A deep sweep |
| Average if all fill | 1,467.33 |  | 2.25 ETH |  |
| Hard stop (reduce-only, 2.25 ETH) | 1,410 | −6.0% |  | Only a real breakdown |

If all three fill and the stop is hit, the loss is 2.25 × (1,467.33 − 1,410) ≈ 129 USDC. If only the first fills and price recovers to the range top at 1,560, the gain is 0.5 × 72 = 36 USDC; with all three filled, 2.25 × 92.67 ≈ 209 USDC. Putting more size deeper raises the reward exactly where a sweep is most likely to have finished. A close-based exit sits above the hard stop: a daily close below 1,450 closes the ladder at the next bounce, whatever the hard stop has done.

## 22.8 Sell ladders above highs

The same logic runs upward, with two changes: up-sweeps are usually shallower (22.2), and the orders are reduce-only, so they can never open a short by accident.

| Order | Depth above an obvious high | Size (share of the flexible part) |
|---|---|---|
| Sell 1 | +0.3% | 25% |
| Sell 2 | +0.8% | 35% |
| Sell 3 | +1.5% | 40% |

Each filled sell gets a matching buy-back bid lower in the range. A sell without a planned buy-back is a decision to hold less, which is fine, but it should be written as one.

## 22.9 Keep score

| Day | Level | Ladder | Deepest fill | Missed by | What followed |
|---|---|---|---|---|---|
| 1 | Range top | Sell just above it | Filled | — | Bought back 5% lower |
| 2 | Breakout retest | Bid 0.1% above the level | None | 0.1% | The breakout ran 4% without it |
| 3 | Second retest | Bid at the level | Filled | — | Price dipped 2% below it the next day |

After twenty or thirty ladders the log shows where fills cluster and how often a bid missed by a few points. That is the evidence for moving the depths, in either direction. Chapter 26 explains why fewer than that proves little.

## 22.10 When a sweep feels like a grind

In quiet, thin markets the textbook sweep, a fast spike through a level and an equally fast snap back, is often replaced by something slower. Price steps down for hours in small lower highs, each bounce a little weaker, and touches the level late in the session. It feels like a breakdown in progress, and sometimes it is. On 21 December 2026, for example, ETH slid from 1,583 to 1,492 in about ten hours of small steps, with BTC drifting to its own level at the same time, instead of making one sharp wick.

![Figure 22.2. Share of ETH days whose lower wick was more than half the day's range. The last quarter of 2026 had more long-wick days than usual, not fewer: the wicks are still there, but the path into them is slower.](../images/grind_wicks.png)

*Figure 22.2. Share of ETH days whose lower wick was more than half the day's range. The last quarter of 2026 had more long-wick days than usual, not fewer: the wicks are still there, but the path into them is slower.*

The daily data says the sweeps have not gone away. Since October 2026, 23% of ETH days ended with a lower wick longer than half the day's range, against an average of 16% since 2021, and the candle bodies were smaller than usual. What has changed is the shape inside the day. Three things slow the descent:

- **Large sellers work orders over time.** TWAP and iceberg selling (Chapter 19) produces exactly this staircase: steady pressure, no single burst, small bounces that get sold.
- **Stops are no longer clustered.** After months of sweeps many traders have widened stops, moved them below round numbers or replaced them with close-based exits (Chapter 21). With no dense pocket of stops just under a level, there is nothing to trigger a sudden cascade, so price drifts instead of dropping.
- **Market makers quote less size.** In a falling, low-volume market they hold less inventory, so each sell order moves price a little and the book refills slowly. The move is made of many small steps rather than one large one.

|  | Fast sweep | Grind into a level | Grind through a level (breakdown) |
|---|---|---|---|
| Path | One or two candles through the level | Hours of lower highs, small bounces sold | Same staircase, then no pause at the level |
| Volume | Spike on the wick, then fades | Rises gradually, often heaviest near the low | Keeps rising after the level breaks |
| Open interest | Drops sharply (stops and liquidations) | Flat or slightly lower | Rises: new shorts are joining |
| BTC | Usually sweeps its own level too | Drifts to its level in step | Breaks its level and stays below |
| Reclaim | Within the hour | Slow, often around a session change or the daily close | None; bounces fail below the level |
| Daily candle | Long lower wick, close well off the low | Long lower wick if it reclaims by the close | Closes near the low, below the level |

The practical answer is to judge the move by where it closes, not by how fast it travels:

1. **Do not chase a grind with a higher bid.** Moving the bid up to catch a slow slide is buying the staircase, the exact thing the ladder is meant to avoid. If the first bid has not filled, leave it.
1. **Spread the bids in price and in time.** A grind often fills the shallow bid late in the session and the deeper one the next day. A ladder of two or three bids (Section 22.7) handles both shapes; one bid tuned for a fast spike handles only one.
1. **Let the close classify it.** A long lower wick back above the level at the daily close is a sweep that happened slowly; keep the fill. A close near the low and below the level is a breakdown; use the exit you wrote before the bid was placed.
1. **Watch BTC's level at the same time.** A slow ETH grind while BTC holds its own level is usually absorption. The same grind while BTC loses its level is the trend-day case in the next section.
1. **Expect fewer, later fills.** Grinds stop a few points short of the bid more often than spikes do. Log the misses (Section 22.9) before deciding the bids are in the wrong place.

## 22.11 When to stand aside

- **Trend days:** volume keeps rising through the level, open interest rises on the way down, and BTC is breaking its own level. Bids fill and keep filling. Cancel the deeper bids once the first one fills on a day like that.
- **News minutes:** books empty out (Chapter 23). A ladder resting through a release may fill all at once at the wick low, which is good, or all at once before a real repricing, which is not. Decide before the event.
- **Margin:** every bid that fills adds exposure at the moment the buffer is thinnest. Check liquidation at the deepest fill, not at today's price.

> **In one line.** Sit where the sweeps end: bids under the lows, sells over the highs, crash stops far away, and nothing in wick range.
