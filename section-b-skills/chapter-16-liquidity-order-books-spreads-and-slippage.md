# Chapter 16 · Liquidity: order books, spreads and slippage

Every price on a chart is the result of someone's order meeting someone else's. Understanding where those orders sit, and how quickly they can disappear, explains most of what traders call manipulation.

## 16.1 The order book

- **Bids** are resting buy orders; **asks** are resting sell orders. The best bid and best ask define the **spread**.
- **Depth** is how much size sits within a given distance of the price, for example within 1%. Deep books absorb large orders with little movement; thin books jump.
- **The book is not the whole story.** Stops and liquidations are invisible orders that turn into market orders only when triggered. They are the fuel behind sweeps (Chapter 19).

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

> **In one line.** Price moves where liquidity is thin: place your orders where others will need to trade, not where everyone is forced to.
