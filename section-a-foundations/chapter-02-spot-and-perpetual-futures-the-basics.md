# Chapter 2 · Spot and perpetual futures: the basics

Almost every crypto trade happens in one of two markets. In the **spot** market you buy the coin itself. In the **perpetual futures** market (perps) you trade a contract that follows the coin's price, usually with borrowed money. They look alike on screen, with the same chart and the same price, but they behave very differently when things go wrong. This chapter explains both from zero, with simple numbers. All examples use ETH at 2,000 USDC.

## 2.1 Spot: owning the coin

When you buy 1 ETH on the spot market for 2,000 USDC, the ETH is yours. You can hold it, move it to your own wallet, or sell it later. If the price rises to 2,400 you are up 400; if it falls to 1,600 you are down 400.

- **The worst case is known:** the most you can lose is what you paid. Nothing can force you to sell.
- **Time is on your side:** there is no expiry and no ongoing cost, so you can wait out a crash.
- **Only long:** spot profits only when the price rises (unless you borrow to short, which is rare for beginners).
- **Capital heavy:** 1 ETH of exposure ties up the full 2,000.

## 2.2 Perpetual futures: trading the price

A perpetual future is a contract between traders that tracks the coin's price and never expires. You do not own any ETH. You hold a **position**: long (you gain when the price rises) or short (you gain when it falls). Instead of paying the full price, you post **margin** as collateral, and the exchange lets you control a position larger than your margin. That ratio is **leverage**.

| Term | Meaning | Example |
|---|---|---|
| Position size (notional) | How much of the coin the contract tracks, in coin or in USDC | 1 ETH = 2,000 USDC notional |
| Margin | Your own money posted as collateral | 500 USDC |
| Leverage | Notional ÷ margin | 2,000 ÷ 500 = 4× |
| Mark price | A fair price the exchange uses for liquidations and unrealised P&L (blends several venues) | Can differ a few dollars from the last trade |
| Unrealised P&L | Profit or loss on the open position at the mark price | ETH 2,100 → +100 |
| Realised P&L | Profit or loss locked in when you close | Close at 2,100 → +100 added to the account |

Profit and loss per coin are the same as spot: a 1 ETH long gains 100 USDC for every 100 the price rises. What changes is the return on **your** money. With 500 of margin, a 10% rise (+200) is a 40% return; a 10% fall is a 40% loss. Leverage magnifies both directions equally.

## 2.3 Margin, maintenance margin and liquidation

The exchange lends you the rest of the position, so it needs your margin to absorb losses. If losses eat the margin down to a small cushion called the **maintenance margin** (often around 1–3% of the position value), the exchange closes the position for you. That forced close is **liquidation**, and you lose what was left of the margin.

For a simple long, the liquidation price is roughly where your remaining equity equals the maintenance margin:

```
margin + (liq − entry) × size = mm × liq × size        ⇒        liq ≈ (entry − margin/size) ÷ (1 − mm)
```

| Margin for 1 ETH at 2,000 | Leverage | Liquidation price (mm 2%) | Price drop that liquidates |
|---|---|---|---|
| 2,000 (no borrowing) | 1× | none in practice | −100% (same as spot) |
| 1,000 | 2× | ≈ 1,020 | ≈ −49% |
| 500 | 4× | ≈ 1,531 | ≈ −23% |
| 200 | 10× | ≈ 1,837 | ≈ −8% |
| 100 | 20× | ≈ 1,939 | ≈ −3% |

![Figure 2.1. The same 1 ETH of exposure held as spot and as perps with different margin. The profit line is identical until the perp is liquidated; after that, the perp is gone and cannot recover, while spot can wait.](../images/basics_spot_vs_perp.png)

*Figure 2.1. The same 1 ETH of exposure held as spot and as perps with different margin. The profit line is identical until the perp is liquidated; after that, the perp is gone and cannot recover, while spot can wait.*

![Figure 2.2. How far the price can fall before liquidation, by leverage at entry. Crypto often moves 3–8% in a day and 20–40% in a bad week.](../images/basics_liq_distance.png)

*Figure 2.2. How far the price can fall before liquidation, by leverage at entry. Crypto often moves 3–8% in a day and 20–40% in a bad week.*

> **Liquidation is worse than a stop.** A stop is your decision, at your price, and leaves you with the rest of your money. Liquidation happens at the exchange's price, often during a cascade when everyone else is being liquidated too, and takes the whole margin. Always place a stop well before liquidation.

## 2.4 Cross and isolated margin

- **Isolated:** each position has its own margin. A losing trade can only lose its own margin; the rest of the account is safe. Good for small, experimental trades.
- **Cross:** all positions share the whole account balance as margin. A position survives longer because it can draw on everything, but a loss on one trade pulls every other position's liquidation price closer.
- **Rule of thumb:** keep a long-term core position in cross only with low leverage; put tactical trades in isolated margin, or size them so their worst loss is small against the account.

## 2.5 Funding: the rent on a perp

A perp has no expiry, so something must keep its price close to spot. That something is **funding**: a small payment exchanged between longs and shorts every few hours (every hour or every 8 hours, depending on the venue). When the perp trades above spot, the rate is positive and **longs pay shorts**; when it trades below, the rate is negative and shorts pay longs. The exchange does not keep it.

| Funding rate | 1 ETH long at 2,000 pays | Per year (approx.) |
|---|---|---|
| +0.01% per 8h (a common baseline) | 0.20 USDC per 8h, 0.60 per day | ≈ 219 USDC, ≈ 11% of the position |
| +0.05% per 8h (crowded longs) | 1.00 USDC per 8h, 3.00 per day | ≈ 1,095 USDC, ≈ 55% of the position |
| −0.01% per 8h (crowded shorts) | longs **receive** 0.20 per 8h | ≈ 219 USDC earned |

Funding is charged on the position value, not on your margin, so with leverage it is a much larger share of your own money: 11% a year on the position is 44% a year on the margin at 4×. Chapter 25 covers this cost in detail. Funding is also information: a high positive rate means longs are crowded (Chapter 6).

## 2.6 Fees

- **Maker** fees apply to limit orders that rest on the order book and wait to be filled; they are the cheapest.
- **Taker** fees apply to orders that fill immediately (market orders, and stops when they trigger); they cost more.
- Typical crypto fees are a few hundredths of a percent per trade. Small on one trade, large on hundreds: a strategy that trades often must earn its fees first.
- On perps the fee is charged on the position value, so 10× leverage means ten times the fee relative to your margin.

## 2.7 Orders you will use

| Order | What it does | Typical use |
|---|---|---|
| Market | Fills now at the best available price | Getting in or out immediately; costs taker fee and slippage |
| Limit | Fills only at your price or better | Buying a pullback, selling into strength |
| Stop market | Becomes a market order when the trigger price is hit | Exiting a losing position; entering a breakout (buy-stop) |
| Take-profit | Closes at a profit target | Taking gains automatically |
| Reduce-only (flag) | Can only shrink a position, never open or flip it | Every stop and take-profit on a perp |
| Post-only (flag) | Cancels instead of filling as a taker | Making sure a limit pays the maker fee |

Chapter 15 turns these into full trade plans. One warning already: a reduce-only order acts on whatever position you hold, so a take-profit placed for a trade that never filled can close part of another position.

## 2.8 Spot and perps side by side

|  | Spot | Perpetual futures |
|---|---|---|
| What you hold | The coin | A contract tracking the price |
| Directions | Long only | Long or short |
| Capital for 1 ETH exposure | The full price | Margin only (e.g. a quarter at 4×) |
| Worst case | Price goes to zero; you can always wait | Liquidation: the margin is lost, often in a fast move |
| Ongoing cost | None (custody aside) | Funding, every few hours |
| Fees | On the amount traded | On the position value, so larger relative to margin |
| Good for | Long-term holding, buying fear, building a core | Short-term trades, hedging, shorting, capital efficiency |
| Main danger | Selling in panic | Leverage that looked small becoming large as price falls |

## 2.9 Same exposure, different risk

Leverage is not only about size; it is about how much room you leave. Consider 1 ETH of exposure three ways:

- **Spot, 2,000 paid:** a fall to 1,200 hurts (−800) but you still hold 1 ETH and can wait for a recovery.
- **Perp, 1,000 margin (2×):** the same fall costs the same −800, and the position survives (liquidation ≈ 1,020).
- **Perp, 500 margin (4×):** liquidated at ≈ 1,531. If ETH then recovers to 2,400, spot is up 400; the 4× perp shows −500 forever.

The hidden danger is that leverage changes with price. A position opened at a modest leverage becomes far more leveraged as the price falls, because the debt stays the same while the collateral shrinks. Chapter 24 shows how a position that was 1.3× near 5,000 became about 4× near 1,500. Plan the leverage you would have **at a crash price**, not at today's price.

## 2.10 A starter checklist

1. Start with spot, or with perps at 1–2× and very small size, until you have a written plan and a journal.
1. Know your liquidation price before you enter, and keep it far beyond any level the market could plausibly sweep.
1. Place the stop and the take-profit with the entry, both reduce-only. Never move a stop further away.
1. Size from the stop: decide how much you are willing to lose (for example 0.5–1% of the account), then size the position so the stop costs exactly that (Chapter 20).
1. Check funding before holding a perp for days. Persistent positive funding is a cost and a crowding signal.
1. Use isolated margin for experiments, so one bad idea cannot endanger everything else.
1. Avoid trading thin hours (weekends, after the US close) with high leverage; cascades start there.

When you are ready to set up accounts and wallets, Chapter 3 walks through the path from a bank account to DeFi, and introduces the wallet and charting tools used in this book.

> **Key idea.** Spot can be wrong for a long time and recover. A leveraged perp has to be right before it runs out of margin. Everything in Section C exists to make sure that never happens.
