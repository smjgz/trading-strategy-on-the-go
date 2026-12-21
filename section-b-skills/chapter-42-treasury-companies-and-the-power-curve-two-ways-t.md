# Chapter 42 · Treasury companies and the power curve: two ways to pay for holding

Listed companies that hold bitcoin or ether as their main asset, such as Strategy for bitcoin and BitMine for ether, are the largest buyers in the market. Watching them buy more as prices rise, it is tempting to see a power curve (Chapter 41) run at enormous size. On the way up the two do look alike. On the way down they behave very differently, because they are funded differently, and so they pay for holding through a bear market in a different currency. This chapter compares the two and shows what an individual holder can borrow from each.

## 42.1 How a treasury company buys

A treasury company raises money by selling its own shares, preferred stock or long-dated convertible bonds, and spends the money on coins. The engine is the share premium, usually written mNAV: the company's market value divided by the value of the coins it holds. While mNAV is above 1, each new share sells for more than the coins behind it, so issuing shares and buying coins raises the coins held per share. Rising prices tend to lift the premium, a higher premium raises more money, and more money buys more coins: a reflexive loop.

- **Up:** buying grows with price and with the premium. In a bull market the buying is large, steady and visible.
- **Down:** the premium shrinks, sometimes below 1. New shares then dilute the holders, so buying slows to a trickle. The coins are not sold, because nothing forces a sale: there is no margin and no liquidation price.
- **Breaking point:** a long spell with mNAV below 1, combined with dividends or interest that must be paid in cash. Strategy has said that in that case it would consider selling bitcoin.

## 42.2 What it looked like in the December 2026 bear market

In the fourth quarter of 2026 Strategy spent about $2.0 billion buying back its own preferred stock and only about $0.38 billion on bitcoin. Through the December crash it kept buying, but only around 500 BTC a week on holdings of about 853,500 BTC, while carrying roughly $24 billion of paper losses at an average cost near $75,000. It was holding through the bear market, not leading the market back up. The premium that drove its 2024–25 buying had already compressed during late 2025.

Sources: The Block, 13 Dec 2026 · The Block, 14 Dec 2026 · The Block, 7 Dec 2026 · Blockworks · CryptoSlate

![Figure 42.1. Schematic, not data. Along a boom-and-bust path the premium rises with momentum and collapses after the top. The treasury company buys hard on the way up and holds on the way down, selling only once the premium has stayed below 1; the power-curve perp shrinks with price, both ways.](../images/treasury_vs_curve.png)

*Figure 42.1. Schematic, not data. Along a boom-and-bust path the premium rises with momentum and collapses after the top. The treasury company buys hard on the way up and holds on the way down, selling only once the premium has stayed below 1; the power-curve perp shrinks with price, both ways.*

## 42.3 Same direction up, opposite behaviour down

|  | Treasury company | Power-curve perp |
|---|---|---|
| Funding | Shares, preferred stock, long-dated bonds | Margin on an exchange |
| Liquidation price | None | Yes; it sets every other rule |
| On the way up | Buys more as price and premium rise | Adds along the curve |
| On the way down | Stops buying, holds; no forced sale | Cuts along the curve, by stops |
| What it pays with | Trust: the premium shrinks or turns to a discount, so it cannot raise money and new shares dilute | Cash: selling low and buying back higher (range cost), plus funding |
| When it pays | Slowly, through the whole downturn | In small pieces, at each step |
| Worst case | Premium below 1 for long, cash obligations due, coins sold | A gap through the stops to liquidation |
| How it recovers | The premium returns and buying restarts | Buy-backs on confirmation, funded by earned margin |

The individual's version has one real advantage: its cost is known in advance and capped by the plan. The range cost per cycle can be estimated (about ½ × k × notional × σ² a year, Chapter 41) and is paid when the trader chooses. Trust is not like that: it can leave slowly for a year and then all at once. The individual's version has one cost it cannot cap: a gap through the stops.

## 42.4 Treasury companies as a market signal

- **Large weekly buys at a healthy premium:** fuel for an uptrend. When they return after a bear market, the cycle has usually turned.
- **Small buys, buybacks of their own securities:** holding, not leading. Expect no help from them at the lows.
- **Premium below 1 for weeks:** watch for forced supply. A sale by a large treasury would be a market event.
- Their filings and premiums are public and weekly, so they are cheap to track alongside ETF flows (Chapter 15).

## 42.5 What an individual can borrow

1. **The treasury shape needs no liquidation price.** Buying hard in the uptrend and holding through the downtrend only works with money that cannot be forced out: spot coins, or long-dated funding. On a perp the same shape is how accounts are liquidated.
1. **So split the roles.** A spot core can behave like a treasury: bought over time, held through the bear market. A perp layer on top follows the power curve: added in the uptrend, cut on the way down, with its cost written down.
1. **Buy back on confirmation, as they do.** Treasury buying restarts when the premium returns; the perp layer's buy-backs start when price confirms a new trend and earned margin can fund them.
1. **Choose your currency of cost knowingly.** Paying in rebalancing fees is a choice to stay solvent and flexible; paying in trust or in liquidation is not.

## 42.6 Reading a treasury company's numbers

| Measure | Formula | Example | Meaning |
|---|---|---|---|
| Coin value held | Coins × price | 100,000 ETH × 1,500 = 150 million | What the company owns |
| Market value | Shares × share price | 180 million | What the market pays for the company |
| mNAV | Market value ÷ coin value | 1.2 | A 20% premium: new shares buy more coins per share |
| Coins per share | Coins ÷ shares | Rising when issuing at mNAV above 1 | The number holders care about |
| Debt and preferred | Face value and yearly cash cost | Interest and dividends due | What could force a sale if the premium disappears |

If the share price fell so that the market value were 120 million against the same 150 million of coins, mNAV would be 0.8. Issuing shares then lowers coins per share, so buying stops. If the company also owed 10 million a year in cash, it would have to find that from other income, new debt, or eventually by selling coins.

## 42.7 Risks in the model

| Risk | How it shows | Signal to watch |
|---|---|---|
| Premium collapse | mNAV falls toward or below 1 | Weekly mNAV; size of new purchases |
| Cash obligations | Interest and dividends due in cash | Cash reserves compared with a year of obligations |
| Refinancing | Bonds due when the coin price is low | Maturity dates |
| Concentration | A few companies hold a large share of supply | Their combined holdings against daily volume |
| Index or rule changes | Removal from indices, accounting changes | Announcements from index providers and regulators |

> **In one line.** A treasury company and a power-curve perp both buy as price rises; only the one without a liquidation price can afford to hold on the way down. Everyone pays to hold through a bear market. Pick the cost you can see and cap.
