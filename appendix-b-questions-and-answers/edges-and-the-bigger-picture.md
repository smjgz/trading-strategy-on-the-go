# Edges and the bigger picture

## What are convertible bonds and preferred shares?

Two ways a company raises money without a liquidation price. A **convertible bond** is a loan with a fixed maturity (often 5+ years) and a low interest rate; in return the lender may swap it for shares if the stock rises past a set price. If the stock falls, the company owes the loan back at maturity, not tomorrow. A **preferred share** is a stake that pays a fixed dividend and ranks ahead of common shareholders; there is usually nothing to repay on a schedule, and a missed dividend is a cost, not a forced sale. Contrast perp margin: the lender (the exchange) can close you out the moment collateral is short.

## I'm travelling for 8 days and won't be monitoring. Keep the position or close everything?

Closing everything turns a planned, survivable position into a realised loss and abandons the thesis; with a stop ladder in place it is not necessary. But an unmonitored position must run on **orders only**: any rule that needs someone to watch an hourly close is switched off while you are away. 'Trip mode' (6 Dec, trip 8–16 Dec, with the Fed on 10 Dec inside it): (A) minimal: replace the manual 1,365 close trigger with a stop of 5 ETH below ~1,340 and drop the 960 layer, giving 1,340 / 1,220 / 1,085 (liquidation ~846 → ~646 → ~186); or (B) lower maintenance: trim 5 ETH into 1,400–1,425 before leaving (leverage ~2.3×, liquidation ~822), keep 1,220 / 1,085 (→ ~611 → ~114). Either way: no adds during the trip, one fixed daily check after the 08:00 close, alerts for the key levels, and decisions only from the written plan. Chosen (6 Dec): checks every ~2 hours from the phone are enough to keep everything as is: the close-based trigger may be seen up to ~2 h late, an alert at 1,365 shortens that, and the stop ladder covers the sleep window and the Fed night.

## Is the loss just the natural cost of leverage in a downtrend? Nobody knew the direction, so is judging it fair?

Judge decisions by what was knowable at the time, not by the outcome (avoid 'resulting'). On that test the loss splits in two. **The market part is not a mistake:** being long ETH and SOL was a thesis bet; direction was unknowable, and most of the drawdown (a 50/50 spot holder would be down ~60%) comes from that bet going against you. **The structural part was a mistake, and it was knowable in advance:** every crypto cycle has produced −70% to −80% drawdowns, so a leveraged position with no rule, no reserve and no trim plan was certain to be forced to sell if one arrived. Measured fairly, against the same perp run with a deleveraging rule rather than against spot, that mistake cost roughly 6k (2.5× rule) to 17k (1.5× band) USDC, plus the emergency deposits (see Case 3). Leverage is also not 'great in uptrends' for free: static leverage falls as price rises, funding costs rent, and staying levered means buying higher. The trims on 4–5 Dec were the right decisions at that point; the error was upstream, in the design.

## If the fundamentals were already back to normal, wouldn't price already be high? Isn't waiting just buying later?

Yes: price leads, flows lag. Bottoms form on bad news, and the first leg up usually comes before ETF flows turn. Waiting for full normalisation does cost the first part of the move. Three things make that cost acceptable. (1) **You are already positioned:** the waiting rule applies only to adds; the existing 20 ETH at ~3× already rides the first leg. (2) **The costs are asymmetric:** adding late costs a few hundred USDC of entry price per add; adding early on a leveraged account and being wrong can trigger forced sales, which is exactly how the 2-year drawdown became permanent. (3) **Size can follow evidence:** leading signals (exhausted liquidations, negative funding, a held higher low) justify small, defined-risk positions, ideally spot with a stop below the low; lagging signals (ETF flows, a confirmed trend) justify full size. You give up the exact bottom in exchange for never being forced out of the position.

## Beyond the chart: how do you read broader sentiment after a crash?

Sort the inputs into three buckets. **Positioning** (liquidations, funding, fear and greed) is contrarian at extremes: on 4–5 Dec 2026 liquidations ran into the billions, mostly longs, the Fear and Greed Index printed record lows, and then hourly liquidations collapsed, which says forced selling was exhausted. **Flows** (spot ETF creations and redemptions) show whether real buyers are back; they were not, after a record month of outflows. **Catalysts** (the Fed meeting on 9 Dec with a hike priced in; the post-quantum headlines that started the slide) set the next volatility window. Washed-out positioning supports a bounce; negative flows and event risk cap it. A recovery needs flows to turn, not just fear to peak.

## Why does a huge holder like Michael Saylor's company just buy and hold instead of hiring a trading team?

Because trading edges don't scale and holding is the product. At that size every order moves the market; selling realises taxable gains; shareholders buy the stock **for** the exposure, so selling would undercut the whole thesis; and missing a few big up-days costs more than the swings you dodge. The lesson for us is how the leverage is built: long-dated corporate financing with **no liquidation price** on the coins, so a 60% drawdown hurts but cannot force a sale. Perp margin is the opposite. The closer our structure gets to "no forced sale", the more buy-and-hold becomes viable. Chapter 38 compares the two in detail.

## Professionals use far more advanced models. Isn't price still almost a random walk?

Mostly, at short horizons, yes: any simple edge is small. But returns are not normal (fat tails, volatility clustering, liquidation cascades), and that structure is what risk management exploits. You do not need to predict; you need to survive the tails and size so that small edges compound.

## If everyone uses AI to trade, won't all these strategies stop working?

Crowded, simple signals do decay. What persists is structural: forced flows (liquidations, stops), different time horizons, and human behaviour under stress. Risk management, position sizing and patience are not crowded out, because they are about not losing, not about being first. The journal tells you whether your own edge survives.

## Is this analysis rule-based?

Largely yes: levels from structure, triggers on closes, OI and funding as context, and fixed risk rules. That is why it can be written down, journaled and partly automated (for example as an app add-on).

## Why do prices move up-down-up-down instead of in one direction? What distribution is it?

Many traders with different horizons, plus liquidity that is consumed and replenished, create zig-zag paths. Returns are fat-tailed with volatility clustering, not normal; individual order sizes follow a power law (many small, a few huge), and order flow is self-exciting, which produces cascades. It resembles statistical-physics systems (superstatistics), but not a simple Boltzmann distribution.
