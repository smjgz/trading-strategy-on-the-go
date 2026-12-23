# Case 1 · ETH core position through the quantum crash

## Background

- Long-term ETH perp on Hyperliquid (portfolio margin), opened in March 2024 near ~3,600 and built by quarterly DCA to 40 ETH at ~3,000 by August 2025, then held without a trade (Appendix C).
- 3 Dec: BTC fell to ~51k (largest one-day drop in two years) after a US quantum-security warning; ~$2B+ liquidated; BTC below its realized price (~52.8k).
- Starting state: 40 ETH perp, liquidation ~1,327, inside the 1,310–1,360 sweep zone below the April 2025 low (~1,385–1,400). Problem: the obvious sweep would liquidate you.

## The market around it: the leverage wipeout

This case happened inside one of the largest leverage flushes on record. Trackers measure different windows and exchanges, so the figures vary, but all of them are large:

| When | Liquidated | Detail |
|---|---|---|
| 3 Dec (post-quantum warnings) | ~$2.5–2.8 billion | About 284,000–310,000 traders liquidated in 24 hours; roughly 83–85% of it longs |
| 4–5 Dec (BTC ~41k, ETH 1,242.66) | ~$3.7–3.9 billion | Counted from the sell-off that began on the evening of 4 December (US time); ranked fifth in CoinGlass's history table |
| 5 Dec, Hyperliquid alone | $646.7 million in one hour | About a third of the platform's previous seven days of liquidations, mostly longs: the cascade through 1,350 to 1,242 |

Together that is more than $6 billion in a few days (an approximate sum across sources). Long liquidations on centralised exchanges ran at their fastest pace in five years, a count that leaves out Hyperliquid. Liquidation data counts positions, not who held them, but around 300,000 accounts on a single day points to many small traders; and 'liquidated' is sometimes partial rather than the whole account.

Through the same week this position went from 40 to 20 ETH by planned steps and two margin deposits, with liquidation kept 15–20% or more away. It took a scheduled reduction rather than a liquidation: the difference between a premium and a penalty in the long-term holding theory (Section C).

Sources: TechFlow / CoinGlass, 3 Dec · TechFlow, 3 Dec ranking · Crypto Briefing via cryptonews.net · CoinGabbar, 4–5 Dec · TechFlow, Hyperliquid 5 Dec · cryptonews.net, five-year pace

## The story in brief

Going into 4 December the position was 40 ETH on the perp, bought in small pieces through 2024–25 and then held for sixteen months of decline, with a liquidation price near 1,327. That sat inside the 1,310–1,360 zone just below a major yearly low, exactly where a sharp move was most likely to sweep. The first decision was therefore not about direction at all: it was to move liquidation out of the zone the market was most likely to visit.

Over 4 December the position was cut in four pieces of 2.5 ETH into rallies at 1,540–1,585, taking it to 30 ETH. Early on 5 December a structural stop below 1,512 fired as the daily support broke, just before a liquidation cascade carried ETH through 1,350 to 1,322. Margin deposits of 3,000 and then 1,000 USDC rebuilt the buffer during the day. When the cycle low finally broke on its third test that evening, a disaster stop cut another 7.5 ETH near 1,285, leaving 20 ETH with liquidation at about 976. ETH printed its low at 1,242.66 within the hour.

From there the plan switched from defence to structure: a ladder of three reduce-only stops below 1,220, 1,085 and 960 with a 5 ETH core left unstopped, written trim triggers, and no adds until leverage fell back under 2.5×. ETH stabilised, reclaimed the broken support the next day, and broke out of an ascending triangle above 1,425 on the evening of 6 December. Small tactical trades taken on that breakout are recorded in Appendix C.

Average sale price ~1,551 on 12.5 ETH: at ETH ~1,405 that kept roughly 1,830 USDC of drawdown off the position compared with holding 40 ETH.

![Figure C1.1. Position size and liquidation after each step. Each piece moved liquidation further from the shaded sweep zone; the margin deposit moved it most.](../images/derisk_ladder.png)

*Figure C1.1. Position size and liquidation after each step. Each piece moved liquidation further from the shaded sweep zone; the margin deposit moved it most.*

![Figure C1.2. ETH-USDT perp, live charts captured during the session. Left: 1h view of the crash, two sweeps (1,350 and 1,322) on peak volume, then the recovery. Right: the last 24 hours, with the capitulation wick and the flat base that followed.](../images/eth_screens.png)

*Figure C1.2. ETH-USDT perp, live charts captured during the session. Left: 1h view of the crash, two sweeps (1,350 and 1,322) on peak volume, then the recovery. Right: the last 24 hours, with the capitulation wick and the flat base that followed.*

![Figure C1.4. ETH 15m, 15:00–19:05: the 18:30–19:00 hour swept 1,364 below and 1,424 above on the day's highest volume, then closed back in the middle of the range.](../images/eth_double_sweep.png)

*Figure C1.4. ETH 15m, 15:00–19:05: the 18:30–19:00 hour swept 1,364 below and 1,424 above on the day's highest volume, then closed back in the middle of the range.*

![Figure C1.3. The whole day in one picture (schematic, rebuilt from the log): crash, sweeps of the cycle-low zone, higher low, and the post-crash range.](../images/eth_day_schematic.png)

*Figure C1.3. The whole day in one picture (schematic, rebuilt from the log): crash, sweeps of the cycle-low zone, higher low, and the post-crash range.*

## What it taught

- The staged de-risk plus a structural stop meant the cascade hit a smaller position.
- The cycle-low zone held twice with violent rejections (absorption), exactly where the liquidation was first placed: moving liquidation out of the sweep zone was the key decision.
- Waiting for hourly closes avoided buying three separate fake-outs (07:00 reclaim that failed, 12:30 poke, 13:05 poke).
- The margin buffer is worth most **before** weekends and thin hours (the crash came Friday 5–6 pm New York time, after US and CME closes).
- One order (a 1,560 limit) was placed without reduce-only: always set reduce-only on de-risk orders.
- Root cause: a perp sized as 'minimal' near ~5k became large relative to equity after the fall to ~1.5k. Leverage was never stress-tested at a crash price (now hard rule 7).

## Honest review: what went wrong

| Mistake | Cost | Lesson |
|---|---|---|
| Leverage never stress-tested from ~5k (1.3× became ~4×) | Root cause of the whole episode | Hard rule 7 (deferred) and Chapter 30 |
| Margin added after the danger, not before (crash Fri NY close; breakdown Sat night) | Forced decisions at the lows | Buffer before weekends and thin hours |
| All cash committed as margin; zero reserve left | No flexibility for the next shock | Keep a reserve outside the position |
| One de-risk limit without reduce-only | Risk of an unintended position | Reduce-only on every exit |
| Analysis errors: 4 Dec 'leans bullish'; 18:00 'pattern failed' called too early; slogan stated as a rule | Confusion, no losses (rules held) | Every read needs invalidation; acceptance before calling a break |

What went right: staged de-risking out of the sweep zone, stops that fired on real breaks (1,512 and 1,285), no chased breakouts, no buying into the breakdown, liquidation never seriously threatened. Process grade: execution good, preparation weak.
