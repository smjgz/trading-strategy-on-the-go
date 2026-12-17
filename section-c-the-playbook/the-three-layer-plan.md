# The three-layer plan

This is the plan the whole book now serves. It came out of a long debate on 8 December 2026, written up in Case 4. The question was blunt: if small tactical trades earn somewhere between −100 and +300 USDC a month, what is the point? The answer was that the point was never the monthly income. A leveraged core held with a clear structure, a known cost per cycle and a large upside is worth having; a strategy that grinds for a few hundred dollars a month is not. The plan has three layers, each with one job.

| Layer | Job | Timeframe | Decides |
|---|---|---|---|
| 1 · Core size | Size up as the market rises, size down as it falls, paying a fixed, known cost per cycle | Cycle trend (weekly) | How big the position is, and which mode: add, hold or de-risk |
| 2 · Daily wave | Place the stop and the re-entry for each layer of the core | Daily swings, with wick and close confirmation | The exact prices where size changes |
| 3 · Intraday trades | Stay close to the market; small gains that support the core build | 1h / 15m | Small, independent trades; never touch the core |

## Layer 1 · Core size with a fixed cost per cycle

The core is a staircase. Each step is a layer of about 5 ETH with its own stop below a daily structure level and its own re-entry just above it. Falling through a step sells that layer; reclaiming the step buys it back. The only cost of a full down-and-up cycle is the gap between each stop and its re-entry, plus slippage and funding. With today's ladder that is roughly **650 USDC per full cycle** (5 ETH at each of three layers, re-entered about 4% above the stop); at 40 ETH it is roughly 2,300 USDC. That is the premium paid for keeping the upside.

- **The cycle trend sets the mode.** Add mode: the weekly makes higher highs and lows (weekly close above the last lower high). De-risk mode: weekly closes below the last higher low. Hold mode: the decline has stopped but no new trend is confirmed. Modes change only on weekly closes.
- **The equity budget is the only hard limit** (hard rule 7): every stop must fire at least ~10% above the liquidation price at that moment, all the way down to the floor. Check the whole chain each time a layer is added.
- **Re-enter close to the stop.** Waiting for leverage to fall back to a ceiling before buying back (the old 2.5× rule) turned a 5 ETH round trip at 1,220 into a 1,870 buy-back, about 3,250 USDC. Re-entering on the daily reclaim, about 4% above, costs about 250 USDC.
- **Above ~3,000, stop adding and take profit into strength.** In the simulations a large position with no taper was wiped out by a crash from the top (Case 4).

## Layer 2 · The daily wave sets the prices

- **Stops** go below a daily swing low, never just under a level that has been tested again and again (that is where the sweep goes: 1,285 → 1,242 on 5 December).
- **Re-entries** wait for a daily close back above the level, then buy the first pullback wick that holds it. Each re-entry gets a tight stop under that wick until it is merged into the core.
- **Merge** a re-entered layer into the core (replace its tight stop with a ladder stop at the daily higher low) once leverage including it is back to ≤ 3× and the ladder chain still passes.
- **Two tries per level.** If a level fails twice, wait for the next one, so a range cannot keep charging the gap.
- **Levels are zones.** Hard stops sit beyond the recent sweep depth for that kind of level, take-profits just ahead of obvious resistance (Chapter 17).
- **Refill in small pieces** (from 14 Dec through resting sweep bids, Card 8). Core ETH reduced in the past is rebuilt 2.5 ETH at a time at intraday support close to a stop placed below the zone, so a failed piece costs about 65–110 USDC.
- **De-risk mode:** sell layers into rejection wicks at daily resistance rather than waiting for stops below.

## Layer 3 · Intraday trades

- Setup cards 1–4, small risk (about 20 USDC per R), at most two losses a day.
- Honest expectancy: roughly −70 to +300 USDC a month at ~40 trades (Case 4). The value is staying in touch with the market and practising execution; any profit is swept into margin for the core.
- Never on the same order set as the core: linked entry brackets only, no stand-alone reduce-only orders that could close core ETH, and shorts on a separate isolated market, not against the ETH core.

> **The plan in one line.** Hold a leveraged core as a staircase: step down at daily structure when the cycle turns down, step back up just above the same levels when it turns up, and treat the small gaps between them as the fixed price of keeping the upside.
