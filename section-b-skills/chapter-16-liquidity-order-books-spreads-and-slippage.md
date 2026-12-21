# Chapter 16 · Liquidity: order books, spreads and slippage

Every price on a chart is the result of someone's order meeting someone else's. Understanding where those orders sit, and how quickly they can disappear, explains most of what traders call manipulation.

## 16.1 The order book

- **Bids** are resting buy orders; **asks** are resting sell orders. The best bid and best ask define the **spread**.
- **Depth** is how much size sits within a given distance of the price, for example within 1%. Deep books absorb large orders with little movement; thin books jump.
- **The book is not the whole story.** Stops and liquidations are invisible orders that turn into market orders only when triggered. They are the fuel behind sweeps (Chapter 20).

## 16.2 Makers, takers and market makers

- A **maker** adds a resting order to the book and usually pays a lower fee or earns a rebate. A **taker** crosses the spread with a market order or a triggered stop and pays the higher fee.
- **Market makers** quote both sides all day and earn the spread. They manage inventory, not direction, and they widen or pull quotes when risk rises: before news, in cascades, on thin weekends.
- When the quotes are pulled, the visible depth is an illusion: the book you saw a minute ago is not the book your market order meets.

## 16.3 Slippage and market impact

A market order consumes the book level by level until it is filled. The average fill is worse than the quoted price by the slippage. A stop-market order in a fast move is the worst case: it triggers into the thinnest book of the day. Limit orders never slip, but they may not fill; that trade-off is the core of execution.

## 16.4 When liquidity vanishes

- **Scheduled news:** quotes are pulled seconds before the release.
- **Cascades:** each liquidation is a market order into a thinner book, which triggers the next liquidation.
- **Weekends and holidays:** fewer participants, wider spreads, deeper wicks.
- **Perp safety nets:** exchanges use insurance funds and, in extreme cases, auto-deleveraging (closing profitable opposite positions) to cover liquidations the book cannot absorb. Know your venue's rules before you need them.

## 16.5 Centralised and on-chain order books

|  | Centralised exchange | On-chain order book (e.g. Hyperliquid) |
|---|---|---|
| Custody | The exchange holds your funds | You keep custody of the collateral through your wallet |
| Transparency | Positions and liquidations are private | Positions and liquidation levels are public |
| Pricing | Internal mark price | Oracle-based mark price, published rules |
| Main risks | Exchange failure, account freezes | Smart-contract, oracle and validator risks; visible positions |

## 16.6 Practical rules

1. Use limit orders for planned entries and exits; accept market orders only when getting out matters more than price.
1. Never place size into a thin book you have not looked at.
1. Keep stop-market orders for survival exits, far away from where liquidity disappears first.
1. Before news and weekends, assume the book is thinner than it looks.

## 16.7 Worked example: walking the book

A buyer sends a market order for 50 ETH into this ask side. The best ask is 1,500.0.

![Figure 16.1. An illustrative order book drawn as cumulative depth: bids in green below the spread, asks in red above. A 50 ETH market buy climbs the red steps until it is filled.](../images/ch16_depth.png)

*Figure 16.1. An illustrative order book drawn as cumulative depth: bids in green below the spread, asks in red above. A 50 ETH market buy climbs the red steps until it is filled.*

| Ask price | Size available | Filled | Cost (USDC) |
|---|---|---|---|
| 1,500.0 | 5 | 5 | 7,500.00 |
| 1,500.5 | 8 | 8 | 12,004.00 |
| 1,501.0 | 12 | 12 | 18,012.00 |
| 1,502.0 | 15 | 15 | 22,530.00 |
| 1,504.0 | 20 | 10 | 15,040.00 |
| Total |  | 50 | 75,086.00 |

The average fill is 1,501.72, which is 0.11% above the best ask. A taker fee of 0.045% adds about 34 USDC. The same 50 ETH bought with resting limit orders at 1,500 would pay no slippage and a maker fee of 0.015%, but it might not fill at all. In a fast market the ask side thins out before the order arrives, and the same order can walk several times as far.

## 16.8 The round-trip cost

Every trade pays the spread, two fees and any slippage. Small per trade, the total grows quickly with frequency and leverage.

| Style | Cost per round trip (of notional) | 20 round trips a month | Same, as a share of margin at 10x |
|---|---|---|---|
| Both sides as maker (limits) | about 0.03% | about 0.6% | about 6% |
| One maker, one taker | about 0.07% | about 1.4% | about 14% |
| Both taker plus slippage | about 0.15% | about 3% | about 30% |

The figures use 0.015% maker and 0.045% taker fees and a small slippage allowance; venues and fee tiers differ. The point holds everywhere: an active trader who takes liquidity every time gives away a large share of the margin each month before the market has done anything.

## 16.9 Liquidity by hour and day

| Time (UTC) | Typical liquidity | What to expect |
|---|---|---|
| 00:00–07:00 (Asia) | Moderate | Range-bound trade, sweeps of Asian session levels |
| 07:00–13:00 (Europe) | Rising | First directional moves of the day |
| 13:00–20:00 (US, overlap with Europe early) | Deepest | Most volume, US data at 13:30 or 12:30, the largest real moves |
| 20:00–00:00 (after the US close) | Thinning | Moves on thin volume; wicks |
| Saturday and Sunday | Thinnest | Sweeps of Friday's levels; deeper wicks; gaps against CME futures |
| Month and quarter end, option expiry | Distorted | Pinning near large strikes, rebalancing flows |

## 16.10 Hidden and disappearing liquidity

- **Iceberg orders** show only a small part of their size; the level keeps refilling as it is hit. Repeated fills at one price without the level disappearing are the clue.
- **Spoofing** is placing large orders with no intention to fill them, to push others into trading. The wall disappears as price approaches. It is illegal in regulated markets and still happens in crypto.
- **Quote fading** is market makers pulling quotes as price moves toward them. It is not manipulation, it is risk management, but the effect is the same: the depth you saw is not there when you need it.
- **Rule:** never base a decision on a single large order in the book. Depth that has stayed for hours means more than a wall that appeared a minute ago.

## 16.11 How much is too much

A position is only as liquid as the book you have to exit into. A practical limit: a single order should be no larger than about a tenth of the depth within 1% of the price, and the whole position no larger than the depth within 2%. On large caps such as BTC and ETH this rarely binds a private trader. On small tokens and on newer markets, including some stock perps after hours, it binds quickly, and the exit costs more than the chart shows.

> **In one line.** Price moves where liquidity is thin: place your orders where others will need to trade, not where everyone is forced to.
