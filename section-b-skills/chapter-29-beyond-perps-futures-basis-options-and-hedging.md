# Chapter 29 · Beyond perps: futures, basis, options and hedging

Perpetual futures are the default tool in crypto, but they are not the only one. Dated futures, options and simple two-legged trades can express a view more precisely, or protect a holding without being stopped out by a wick.

## 29.1 Dated futures and the basis

- A dated future settles on a fixed day. Its price differs from spot by the **basis**, which reflects the cost of carrying the asset and the demand for leverage.
- **Contango** (future above spot) is normal in bull markets; **backwardation** (future below spot) appears in fear.
- **Cash and carry:** buy spot and sell the future; the basis is locked in as a return if both legs are held to expiry. It is not free money: it needs capital on two venues and careful margin.

## 29.2 Funding as a trade

Long spot and short the same amount of perp is close to price-neutral and collects funding while funding is positive. The risks are funding turning negative, the short leg being liquidated in a spike if it is not margined well, and the venues themselves.

## 29.3 Options in one page (Chapter 30 goes deeper)

| Term | Meaning |
|---|---|
| Call | The right to buy at the strike price until expiry |
| Put | The right to sell at the strike price until expiry |
| Premium | The price of the option; the most a buyer can lose |
| Implied volatility | The market's expectation of future swings; high after crashes, so insurance is dearest when it feels most needed |
| Protective put | Own the asset, buy a put below: losses are capped and a wick cannot stop you out |
| Covered call | Own the asset, sell a call above: earn premium, give up gains above the strike |

## 29.4 Three ways to protect a holding

| Tool | Cost | Weakness |
|---|---|---|
| Stop-market order | Free until it fires, then the sweep gap | Fires on a wick; sells at the worst tick |
| Protective put | The premium, paid up front | Expensive when volatility is high; expires |
| Short perp on a correlated asset | Funding and fees | The hedge can lose while the holding also loses if the two decouple |

## 29.5 The basis in numbers

If ETH trades at 1,500 and the three-month future at 1,530, the basis is 30, or 2% for three months. Annualised that is about 8.2% (1.02⁴ − 1). A cash-and-carry trader buys 1 ETH spot and sells the future; at expiry the two prices meet, and the 30 is earned whatever ETH has done.

| ETH at expiry | Spot leg | Future leg | Total |
|---|---|---|---|
| 1,200 | −300 | +330 | +30 |
| 1,500 | 0 | +30 | +30 |
| 1,800 | +300 | −270 | +30 |

The return is fixed; the risks are not. The short future needs margin, and if ETH rallies hard the losses on it must be paid in cash before expiry, while the matching gain sits in the spot leg on another venue. Most failed carry trades fail on that margin, not on price.

## 29.6 Hedges compared

![Figure 29.1. Profit or loss at expiry on 1 ETH bought at 1,500, unhedged and with three hedges. Option prices are assumed for illustration: a 1,350 put at 45 and a 1,700 call sold at 40.](../images/ch29_hedges.png)

*Figure 29.1. Profit or loss at expiry on 1 ETH bought at 1,500, unhedged and with three hedges. Option prices are assumed for illustration: a 1,350 put at 45 and a 1,700 call sold at 40.*

| Hedge on 1 ETH bought at 1,500 | Worst case | Best case | Cost |
|---|---|---|---|
| None | Down to zero | Unlimited | Nothing |
| Short 1 ETH perp | Flat (price risk removed) | Flat | Funding, if positive |
| Buy a 1,350 put for 45 | −195 (1,500 − 1,350 + 45) | Unlimited, less 45 | 45, about 3% of the price |
| Collar: buy the put, sell a 1,700 call for 40 | −155 | +195 | 5 net |

Each hedge buys a different shape. The perp short removes everything, gains included. The put keeps the upside and caps the loss for a fee. The collar pays for the put by giving up gains above 1,700. None of them can be triggered by a wick: an option pays on the price at expiry, or whenever you choose to sell it.

## 29.7 What protection costs over time

A put 10% below the price for one month at about 3% of the price looks cheap once. Rolled every month for a year, the same protection costs about a third of the position's value. Permanent insurance is expensive; short insurance for a known risk, such as a weekend away or an event, is reasonable.

| Need | Better tool |
|---|---|
| Protection over a known short window (an event, a trip) | A short-dated put, or reducing the position |
| Protection over months | Lower leverage, a stable reserve (Chapter 28), and crash-only stops |
| Income on a holding you would sell higher anyway | A covered call at that price |
| Removing price risk to earn a spread | Spot plus short perp or short future |
| Hedging ETH using BTC (deeper market) | Short BTC worth about beta × the ETH value (Chapter 12) |

## 29.8 Hedging one coin with another

A hedge in a related coin works only as well as the relationship. With ETH's beta to BTC at about 1.1, 10,000 USDC of ETH is hedged by about 11,000 USDC of short BTC. If ETH then falls 20% while BTC falls 10%, the hedge earns 1,100 and the holding loses 2,000: the gap is the cost of hedging with the wrong asset. That is basis risk, and it is largest in the coin-specific moves a hedge is often bought for.

## 29.9 Before using any of these

1. Write what the hedge is for and when it ends.
1. Check the margin each leg needs in the worst move, on each venue.
1. Price the hedge as a yearly cost, not a one-off fee.
1. Remember that a hedge and the holding are one position: review them together.

> **In one line.** Learn what each instrument is for before using it: the right tool can hold a view through a wick that would stop a perp out.
