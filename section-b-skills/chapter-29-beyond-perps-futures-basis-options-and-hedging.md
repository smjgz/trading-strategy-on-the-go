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

> **In one line.** Learn what each instrument is for before using it: the right tool can hold a view through a wick that would stop a perp out.
