# Chapter 17 · Market microstructure: how prices are formed and how algorithms trade the book

Chapter 5 described market structure as the swings a chart draws. This chapter goes underneath the chart, to the machinery that produces each price: the venues and the links between them (the macro structure), and the order book, queues and order flow inside each venue (the micro structure). It explains the standard models professionals use to think about the book, how algorithmic and systematic traders make money from it, what manipulation such as spoofing looks like, and what a private trader can realistically take from all of it. Chapter 16 covered the basics of liquidity and slippage; this chapter builds on it.

## 17.1 Two levels of structure

|  | Macro structure | Micro structure |
|---|---|---|
| Question | Where is the asset traded, by whom, and how are the venues linked? | How does a single book turn orders into a price, second by second? |
| Units | Venues, products, participants, flows | Orders, queues, ticks, trades, cancels |
| Time scale | Hours to months | Milliseconds to minutes |
| Examples | Perps lead spot; ETF flows arrive in US hours; funding links perp and spot | Queue priority; imbalance at the best bid; a wall that disappears |
| What it tells a trader | Which venue and session moves price, and why a shock spreads the way it does | Where to place an order, what a book signal is worth, and what is noise or bait |

## 17.2 The macro structure of crypto markets

Crypto is traded around the clock on many venues at once. Each type plays a different role, and the links between them are what keep prices aligned:

| Venue type | Examples of what trades there | Role in price formation |
|---|---|---|
| Large centralised perp exchanges | BTC, ETH and SOL perpetual futures | Most volume and leverage; usually where price is discovered first in fast moves |
| Centralised spot exchanges | Coins against USDT, USDC, USD | Where coins actually change hands; follows perps within seconds |
| On-chain order-book perps | Hyperliquid and similar | Transparent books and positions; growing share of perp volume (Chapter 34) |
| Regulated futures and ETFs | CME futures, spot ETFs | Institutional flow; active mainly in US hours; ETF creations happen after the US close |
| Automated market makers | Pools on Ethereum, Solana and others | Price follows the big venues through arbitrage; important for smaller tokens |
| Over-the-counter desks | Block trades for funds and treasuries | Large size away from the books; shows up later as hedging and rebalancing |

Three arbitrage links tie the venues together. Cross-venue arbitrage keeps the same coin's price within a few basis points across exchanges. Funding and basis tie perps to spot: when perps trade above spot, funding rises until longs pay enough for arbitrageurs to sell perps and buy spot (Chapter 31). And on-chain arbitrage keeps AMM pools in line with the centralised books, which is why a pool's price is usually a follower, not a leader.

## 17.3 How the structure responds to a shock

When news hits or a large holder sells, the response spreads through the structure in a fairly regular order:

| When | What happens | Where you see it |
|---|---|---|
| Seconds | Fast traders hit the perp books; market makers widen spreads and pull size | Wider spreads, a fast candle on the perp chart |
| Seconds to minutes | Cross-venue arbitrage drags spot and other venues along | Spot catches up; small gaps between venues close |
| Minutes | Stops and liquidations trigger in clusters, adding forced orders in the same direction | Long wicks, open interest dropping sharply (Chapter 21) |
| Minutes to hours | Liquidity returns; the wick is partly or fully retraced; funding adjusts | Book refills; funding flips or normalises |
| Hours to days | Slower money reacts: ETF flows in the next US session, treasury purchases, rebalancing | Daily closes, ETF flow reports, on-chain transfers |

The order matters for a private trader. The first move is made by the fastest participants and is usually overdone, because it runs through thin books and forced orders. The slower money arrives later and decides whether the move holds. That is the structural reason behind this book's habit of judging moves by the daily close rather than by the first candle.

## 17.4 Inside one venue: the limit order book

A central limit order book matches orders by price first and time second. At each price, orders form a queue; the oldest order at the best price trades first. A few details shape everything that follows:

| Feature | What it is | Why it matters |
|---|---|---|
| Tick size | The smallest price step | A large tick relative to price makes queues long and queue position valuable |
| Queue position | Your place in line at a price | Early orders fill first; late ones fill mostly when price is about to go through the level |
| Maker and taker | Resting order versus order that crosses the spread | Makers earn a lower fee or a rebate but risk being picked off; takers pay for certainty |
| Cancels | Most resting orders are cancelled, not filled | Displayed size is an offer that can vanish, not a promise |
| Matching rules | How a venue orders actions | Small rule differences change who wins the race |

On-chain books add their own rules. On Hyperliquid, the chain sorts actions inside each block before matching: actions that send no GTC or IOC orders, which includes post-only orders, come first, then cancels, then actions that send GTC or IOC orders. The effect is that a maker can cancel or re-quote before a taker arriving in the same block hits a stale price, a design meant to protect liquidity providers. Everything on such a book is public, which makes it easier to study and easier for others to study you.

## 17.5 Mid, weighted mid and the microprice

![Figure 17.1. An illustrative ETH book. The best bid has 42 ETH and the best ask only 8, so the next trade is more likely to lift the ask than to hit the bid. A fair-price estimate should lean toward the ask.](../images/micro_book.png)

*Figure 17.1. An illustrative ETH book. The best bid has 42 ETH and the best ask only 8, so the next trade is more likely to lift the ask than to hit the bid. A fair-price estimate should lean toward the ask.*

The mid-price, halfway between the best bid and ask, is the usual reference. It ignores how much size sits on each side. Two better estimates use the imbalance at the top of the book, I = bid size ÷ (bid size + ask size):

| Estimate | Formula | Example of Figure 17.1 |
|---|---|---|
| Mid | (bid + ask) ÷ 2 | 1,499.95 |
| Weighted mid | I × ask + (1 − I) × bid | 0.84 × 1,500.0 + 0.16 × 1,499.9 = 1,499.984 |
| Microprice (Stoikov, 2018) | Mid plus an adjustment learned from data: the expected future mid given the current imbalance and spread | Usually between the mid and the weighted mid |

The weighted mid overreacts: a single large order can swing it to the other side of the spread. The microprice fixes this by measuring, from history, how far the mid actually moved after each level of imbalance, and adding that expected move to the current mid. It is the best simple estimate of where the price is heading in the next few seconds, which is why market makers centre their quotes on something like it rather than on the mid. For a private trader the lesson is qualitative: when the side you want to join is much thicker than the other, the price is more likely to move away from you before you fill.

## 17.6 Order flow imbalance

Imbalance in the book is a snapshot. Order flow imbalance (OFI) measures the change: over a short window, it adds up the size added at the best bid, minus size removed from it, minus size added at the best ask, plus size removed from it. Cont, Kukanov and Stoikov (2014) showed that over windows of seconds to minutes, price changes are close to proportional to OFI, and that the slope is smaller when the book is deeper. Two related measures:

- **Trade flow imbalance:** buyer-initiated volume minus seller-initiated volume. Simpler to compute from public trades, slightly weaker than OFI.
- **VPIN** (Easley, López de Prado and O'Hara): the share of volume that is one-sided over volume buckets, used as a gauge of 'toxic' flow, meaning flow from traders who know something. Market makers widen or pull quotes when it rises.

These signals are real but short-lived. Their predictive power decays within seconds to minutes, and capturing it requires fast data, low fees and the ability to trade at the touch. For anyone trading from a phone, their use is descriptive: a sustained one-sided flow that does not move price means someone is absorbing it (an iceberg or a large passive buyer or seller), which often marks a level that will hold.

## 17.7 The standard models of the order book

Academic and industry work has produced a small set of models that most professionals use to think about the book. Each explains one piece of behaviour:

| Model | Core idea | What it explains | Use for a trader |
|---|---|---|---|
| Roll (1984) | Prices bounce between bid and ask, so successive price changes are negatively correlated | Estimates the effective spread from trades alone: spread ≈ 2 × √(−covariance of successive changes) | Spread estimates where no book data exists |
| Kyle (1985) | An informed trader hides orders among noise traders; a market maker sets price from total order flow | Price moves in proportion to net order flow: Δp = λ × flow; λ measures illiquidity | Kyle's lambda as a depth gauge; why informed traders split orders |
| Glosten–Milgrom (1985) | Makers lose to informed traders and recover it from uninformed ones through the spread | The spread exists even without costs, and widens when more informed traders are present | Why spreads blow out around news |
| Zero-intelligence (Farmer and others, 2005) | Orders arrive and cancel at random rates | Much of spread size and book shape follows from order rates and tick size alone | Book patterns are not always intentional |
| Avellaneda–Stoikov (2008) | A market maker sets quotes around a reservation price that depends on inventory and risk aversion | Why makers skew quotes as inventory builds, and how spread depends on volatility | Read quote skew as a clue to makers' inventory |
| Cont–Stoikov–Talreja (2010) | Book levels as queues with random arrivals, cancels and trades | Probability the price moves up before down given the queues | Why thin queues at the best price get taken out |
| Hawkes processes | Each order makes more orders more likely for a while | Clustering of trades and volatility bursts | Activity begets activity: fast markets stay fast for a while |
| Propagator model (Bouchaud and others, 2004) | Each trade's impact decays over time; order flow is long-memory | How prices stay efficient although large orders are split | Why impact partly reverts after a large order |
| Square-root law | Impact of a large order ≈ volatility × √(size ÷ daily volume) | Impact grows less than proportionally with size | Sizing and splitting orders (Chapter 19) |

A worked Glosten–Milgrom example shows why spreads widen around news. Suppose ETH is worth either 1,480 or 1,520 with equal chances after an announcement, and a fraction μ of traders already know which. Each buy order raises the chance that the value is high, so the maker sets the ask at the expected value given a buy, and the bid at the expected value given a sell. The spread works out to μ × (1,520 − 1,480). With 5% informed traders it is 2 dollars; with 30%, 12 dollars. Nothing about fees or risk is needed: the spread is the price of trading against people who may know more.

## 17.8 Market making in practice

![Figure 17.2. Avellaneda–Stoikov quotes for an ETH maker with illustrative parameters. With no inventory the quotes straddle the mid. A maker who is long shades both quotes down, to sell more easily and buy less; a short maker does the opposite.](../images/micro_as.png)

*Figure 17.2. Avellaneda–Stoikov quotes for an ETH maker with illustrative parameters. With no inventory the quotes straddle the mid. A maker who is long shades both quotes down, to sell more easily and buy less; a short maker does the opposite.*

A market maker earns the spread and loses to adverse selection and to inventory moving against it. The Avellaneda–Stoikov model turns this into two rules: quote around a reservation price that moves against your inventory, and set the spread wider when volatility or risk aversion is higher. Real makers add three more:

- **Centre on the microprice,** not the mid, so the quotes lean with the book.
- **Pull or widen quotes when flow turns toxic:** on news, when VPIN rises, when other venues move first. This is why liquidity vanishes exactly when it is needed (Chapter 16).
- **Hedge inventory elsewhere,** often on another venue or with the perp, which is one of the channels that carries a move from one book to the others.

The practical reading: when quotes on one side keep getting thinner and stepping back while the other side holds, the makers are long or short and leaning. In a quiet range, makers are the main liquidity and their inventory limits are part of why ranges hold; when a move overwhelms those limits, they stop absorbing and the range breaks.

## 17.9 How price responds to a large order

![Figure 17.3. The typical shape of price impact around a large order split into many pieces. Impact grows roughly with the square root of the amount done, peaks when the order finishes, then partly reverts. Studies find that roughly two-thirds of the peak tends to remain.](../images/micro_impact.png)

*Figure 17.3. The typical shape of price impact around a large order split into many pieces. Impact grows roughly with the square root of the amount done, peaks when the order finishes, then partly reverts. Studies find that roughly two-thirds of the peak tends to remain.*

The shape in Figure 17.3 has two consequences. For whoever executes the order, the cost is the peak minus what stays, which is why execution algorithms spread orders out (Chapter 19). For everyone else, the partial reversion after a large order finishes is a small, repeated opportunity: the last pieces of a large sell often mark a local low, which is one reason resting bids below a slow sell-off can fill near the end of it (Section 22.10).

## 17.10 How algorithmic and systematic traders trade around the structure

| Type | What it looks for | Footprint on the chart or book | What it means for you |
|---|---|---|---|
| Market makers | Spread capture with controlled inventory | Steady two-sided quotes; skew as inventory builds; quotes pulled in fast markets | Provide most of the liquidity you trade against; they leave first in a crisis |
| Cross-venue and basis arbitrage | Price gaps between venues; perp–spot basis; funding | Prices aligned within basis points; funding mean-reverting | Keeps prices fair; makes cross-venue 'free money' rare |
| Latency arbitrage | Reacting to a move on one venue before others update | Stale quotes picked off within milliseconds | Never race them; rest orders or use post-only |
| Order-flow and imbalance traders | OFI, microprice, trade imbalance | Small, fast trades in the direction of book pressure | Short-horizon edge only; not usable from a phone |
| Liquidation and stop hunters | Clusters of stops and liquidation prices (visible on-chain or estimated) | Fast wicks through obvious levels that snap back (Chapters 21 and 22) | Keep stops away from obvious levels; rest bids where the sweep ends |
| Momentum ignition | Triggering a burst with aggressive orders, then trading against the followers | A sudden spike on little news, quickly reversed | Do not chase the first spike; wait for the close |
| Execution algorithms of large funds | Filling a big order with little impact (TWAP, VWAP, POV) | A slow staircase with regular small prints | Explains grinds; the end of the program often marks the turn |
| Systematic trend and carry funds | Daily or weekly signals (Chapter 35) | Flows clustered around daily closes and month ends | Daily closes carry more information than intraday swings |
| On-chain searchers (MEV) | Ordering advantages on AMMs: sandwiching, back-running | Worse prices on large AMM swaps | Use limits, private routing or order books for size |

## 17.11 Spoofing, layering and other manipulation

![Figure 17.4. A schematic depth heatmap built from simulated data. A large bid sits a few dollars under the price and steps away as price approaches, never trading; it exists to make buyers look strong. Later a large ask appears above the price while the same trader sells.](../images/micro_spoof.png)

*Figure 17.4. A schematic depth heatmap built from simulated data. A large bid sits a few dollars under the price and steps away as price approaches, never trading; it exists to make buyers look strong. Later a large ask appears above the price while the same trader sells.*

| Practice | What it is | Signs |
|---|---|---|
| Spoofing | Placing large orders with the intent to cancel them before they trade, to push others' prices | Large orders near but not at the touch that move away as price approaches |
| Layering | Several spoof orders at different prices to create a false wall of depth | A staircase of size on one side that disappears together |
| Quote stuffing | Flooding a venue with orders and cancels to slow others down | Bursts of order updates with little trading |
| Wash trading | Trading with yourself to fake volume | Volume without price or open-interest change; common on small venues and tokens |
| Momentum ignition | Aggressive orders to start a move, then trading against those who follow | Spike and quick reversal on no news |
| Painting the close | Trading near a reference time to move a closing or settlement price | Unusual activity in the final minutes before a daily or monthly close |

In regulated markets these practices are illegal. The Dodd-Frank Act of 2010 explicitly outlawed spoofing in US futures markets. A London trader, Navinder Sarao, pleaded guilty in 2016 to spoofing linked to the May 2010 'flash crash', and in 2020 JPMorgan agreed to pay about 920 million dollars to settle charges of spoofing in metals and Treasury futures. Enforcement in crypto is weaker and varies by venue and country, so the same patterns are more common there. On-chain books make them easier to see: every order, cancel and wallet is public.

How to protect yourself:

- **Do not trade on displayed walls.** Treat any large resting order that has not traded as information about intent, not commitment. A wall that keeps moving with the price is a warning, not support.
- **Trust what trades, not what rests.** Executed volume, open-interest changes and daily closes cannot be cancelled.
- **Watch cancel behaviour.** A level whose size vanishes as price approaches is bait; a level that absorbs repeated selling without moving is real.
- **Avoid tiny tokens and venues with suspicious volume** when sizing up: wash trading inflates apparent liquidity.

## 17.12 What a private trader can use

1. **Do not compete on speed.** Every edge measured in seconds belongs to someone with better data and lower costs. Rest orders and let the fast traders come to you.
1. **Rest orders where forced flow ends,** not where it starts: below obvious lows and above obvious highs, sized and spaced as in Chapter 22.
1. **Lean with the book when placing limits.** Join the thin side if you want a fill soon; expect slow fills or none when joining the thick side.
1. **Use post-only for resting orders** so a fast move cannot turn your limit into an expensive taker fill.
1. **Read absorption.** Heavy selling that fails to move price, or a level that keeps refilling, means a large patient buyer. That is better support than any displayed wall.
1. **Judge moves by the close.** The fastest participants move price first and overshoot; slower money decides whether the move holds (Section 17.3).
1. **Mind the session.** Books are thinnest at weekends and in the hours between Asian and US activity; that is when sweeps are cheapest to run (Chapter 16).

> **In one line.** Prices are made first by the fastest traders on the thinnest books and confirmed later by slower money; read the book for intent but trust only what trades, never race the algorithms, and place patient orders where their forced flow runs out.
