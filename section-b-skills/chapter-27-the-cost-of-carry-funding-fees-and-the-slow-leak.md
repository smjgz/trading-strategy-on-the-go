# Chapter 27 · The cost of carry: funding, fees and the slow leak

A perp has no expiry, so the exchange keeps its price near spot with **funding**: a payment between longs and shorts every 8 hours (hourly on some venues). When funding is positive, longs pay shorts. For a long-term leveraged holder it is a rent on the whole **notional**, paid out of **equity**, and it quietly raises the liquidation price.

## Worked example: 20 ETH at ~1,395 with ~8,765 equity

| Funding per 8h | Cost per day | Cost per year | Share of equity (~8,765) | Liquidation drift per year |
|---|---|---|---|---|
| +0.0028% (today) | ~2.3 USDC | ~855 USDC | ~10% | +~44 |
| +0.01% (normal bull market) | ~8.4 USDC | ~3,050 USDC | ~35% | +~156 |
| +0.03% (euphoria) | ~25 USDC | ~9,200 USDC | ~105% | +~470 |

The leverage multiplies the rent: you pay on 27,900 of notional with 8,765 of equity. At a normal bull-market rate, a year of funding costs about a third of the equity: the uptrend has to outrun the leak.

## What funding tells you, and what it doesn't

- **Positioning:** high positive funding means crowded longs (fuel for a long squeeze); negative means crowded shorts (fuel for a short squeeze). Chapter 6: positioning, not timing.
- **Cost:** for a position held for months, the average rate matters more than any single print.
- **It compounds against you in exactly the wrong regime:** funding is highest in euphoric rallies, when leverage feels safest and the reversal risk is largest.

## The other leaks

- **Trading fees:** every trim, add and stop fill pays a fee (taker for market and stop-market orders). The hysteresis gap from Chapter 26 also keeps fees down.
- **Slippage:** stop-markets in a spike fill below the trigger; it is a real, if irregular, cost.
- **Spot has none of these:** no funding, no liquidation, no drift. That is the long-run case for holding the long-term part in spot.

## Spot-equivalent: the honest size of the position

Divide equity by price to see what you would own with no leverage: 8,765 ÷ 1,395 ≈ 6.3 ETH. The 20 ETH perp is 6.3 ETH of your own money plus ~13.7 ETH borrowed. Funding is the rent on those 13.7.

## Rules

1. Check funding on every review: today's print and the 7-day average.
1. Treat a sustained rate above ~+0.01% per 8h as a cost signal: it argues for trimming into strength or for spot over perp, and it is a crowding warning.
1. Recompute liquidation weekly, not just after trades: funding and fees move it even when you do nothing.
1. When cash arrives, prefer spot for a long-term holding and use perp only for the leveraged slice you can afford to rent.
1. Pyramid adds (Chapter 26) also add rent: include the funding cost when deciding whether an add is worth it.

> **Live example.** On the night of 5 Dec, liquidation moved from 976.28 to 976.32 with no trade at all: that is funding and fees, tiny when funding is flat. At +0.01% the same drift would be ~0.4 per day.
