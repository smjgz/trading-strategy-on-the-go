# Chapter 30 · The cost of carry: funding, fees and the slow leak

A perp has no expiry, so the exchange keeps its price near spot with **funding**: a payment between longs and shorts every 8 hours (hourly on some venues). When funding is positive, longs pay shorts. For a long-term leveraged holder it is a rent on the whole **notional**, paid out of **equity**, and it quietly raises the liquidation price.

## 30.1 Worked example: 20 ETH at ~1,395 with ~8,765 equity

| Funding per 8h | Cost per day | Cost per year | Share of equity (~8,765) | Liquidation drift per year |
|---|---|---|---|---|
| +0.0028% (today) | ~2.3 USDC | ~855 USDC | ~10% | +~44 |
| +0.01% (normal bull market) | ~8.4 USDC | ~3,050 USDC | ~35% | +~156 |
| +0.03% (euphoria) | ~25 USDC | ~9,200 USDC | ~105% | +~470 |

The leverage multiplies the rent: you pay on 27,900 of notional with 8,765 of equity. At a normal bull-market rate, a year of funding costs about a third of the equity: the uptrend has to outrun the leak.

## 30.2 What funding tells you, and what it doesn't

- **Positioning:** high positive funding means crowded longs (fuel for a long squeeze); negative means crowded shorts (fuel for a short squeeze). Chapter 7: positioning, not timing.
- **Cost:** for a position held for months, the average rate matters more than any single print.
- **It compounds against you in exactly the wrong regime:** funding is highest in euphoric rallies, when leverage feels safest and the reversal risk is largest.

## 30.3 The other leaks

- **Trading fees:** every trim, add and stop fill pays a fee (taker for market and stop-market orders). The hysteresis gap from Chapter 29 also keeps fees down.
- **Slippage:** stop-markets in a spike fill below the trigger; it is a real, if irregular, cost.
- **Spot has none of these:** no funding, no liquidation, no drift. That is the long-run case for holding the long-term part in spot.

## 30.4 Spot-equivalent: the honest size of the position

Divide equity by price to see what you would own with no leverage: 8,765 ÷ 1,395 ≈ 6.3 ETH. The 20 ETH perp is 6.3 ETH of your own money plus ~13.7 ETH borrowed. Funding is the rent on those 13.7.

## 30.5 Rules

1. Check funding on every review: today's print and the 7-day average.
1. Treat a sustained rate above ~+0.01% per 8h as a cost signal: it argues for trimming into strength or for spot over perp, and it is a crowding warning.
1. Recompute liquidation weekly, not just after trades: funding and fees move it even when you do nothing.
1. When cash arrives, prefer spot for a long-term holding and use perp only for the leveraged slice you can afford to rent.
1. Pyramid adds (Chapter 29) also add rent: include the funding cost when deciding whether an add is worth it.

## 30.6 How the rent adds up

![Figure 30.1. Funding paid on 10,000 USDC of long perp exposure held for a year, at three constant annual rates. Real rates move every hour; the lines show the scale of the cost, not a forecast.](../images/ch27_carry.png)

*Figure 30.1. Funding paid on 10,000 USDC of long perp exposure held for a year, at three constant annual rates. Real rates move every hour; the lines show the scale of the cost, not a forecast.*

At 10% a year, a modest bull-market rate, holding 10,000 USDC of exposure costs about 83 USDC a month and 1,000 a year. The cost is on the exposure, not on the margin: with 2,000 USDC of margin behind that position, a year of funding takes half of it. The figure is also a break-even line: the position has to rise by the funding rate just to stand still.

## 30.7 Converting funding rates

| Per hour | Per 8 hours | Per day | Per year (approximate) |
|---|---|---|---|
| 0.00125% | 0.01% | 0.03% | 11% |
| 0.0025% | 0.02% | 0.06% | 22% |
| 0.00625% | 0.05% | 0.15% | 55% |
| −0.00125% | −0.01% | −0.03% | −11% (longs are paid) |

Venues quote funding per hour or per 8 hours. Hyperliquid pays every hour; 0.00125% per hour there is the same rent as 0.01% per 8 hours elsewhere. Annualising is the quickest way to compare funding with the interest on cash.

## 30.8 Where the rate comes from

- **An interest part:** a small fixed amount that reflects the cost of borrowing dollars against the coin. On many venues it sets the default near 0.01% per 8 hours when the market is balanced.
- **A premium part:** the gap between the perp's price and the spot index. When buyers push the perp above spot, the premium is positive and longs pay more; when the perp trades below spot, shorts pay.
- **Caps:** most venues limit how far funding can move per period, so in extreme moves the perp can stay away from spot for longer than funding alone would allow.

## 30.9 Three ways to hold the same exposure for a year

| Way to hold 10 ETH | Capital tied up | Yearly cost (illustrative) | Liquidation risk |
|---|---|---|---|
| Spot | The full value | None, beyond custody | None |
| Perp at 10% funding | A fraction (margin) | About 10% of the value, paid hourly | Yes, and it rises with the funding paid |
| Dated future at 8% basis | A fraction (margin) | About 8%, fixed at the trade, paid through the price | Yes, but no rate surprises before expiry |
| Spot bought with borrowed USDC | A fraction (collateral) | The borrowing rate, variable | Yes, on the loan |

Leverage in any form costs money. The question is which version charges the least for the exposure you actually need, and which one can force a sale at the wrong moment.

## 30.10 Funding as information

- **Persistent high funding in a rally** means the rally is being bought with leverage. It can run for weeks, but the cost to stay long rises and the drop, when it comes, is sharper.
- **Negative funding after a crash** means shorts are crowded and longs are paid to hold. In early December 2026 SOL funding turned negative right after the crash, and SOL led the rebound (Chapter 7).
- **Funding that differs between venues** shows where the crowd is. A gap is also a trade for arbitrage desks, which keeps it small most of the time.

## 30.11 Measuring your own carry

1. Read 'funding since open' on the position screen (Figure 33.3 shows one) once a week.
1. Write it in the journal next to the position's unrealised result, so the rent is visible beside the return.
1. Each month, divide the month's funding by the average exposure and annualise it. That is your real rate, not the one on today's screen.
1. Compare it with what the same exposure would cost as spot or as a dated future.

> **Live example.** On the night of 5 Dec, liquidation moved from 976.28 to 976.32 with no trade at all: that is funding and fees, tiny when funding is flat. At +0.01% the same drift would be ~0.4 per day.
