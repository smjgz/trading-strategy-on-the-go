# Chapter 33 · When setups fail

## Failure is part of the plan

Good setups still fail 30–50% of the time. The playbook makes failures cheap (a pre-defined loss) or free (no entry because the trigger never fired). On 5 Dec the close rule cost nothing; buying a poke at 1,415–1,419 would have cost ~30–40 points per ETH.

## A failed pattern is a signal the other way

Traders who positioned for the pattern are trapped; their stops beyond the opposite side become fuel. *From failed moves come fast moves.*

|  | What happens | What it tells you |
|---|---|---|
| Breakout | Close beyond, holds the retest | Pattern worked |
| Fake-out (sweep) | Pokes beyond, closes back inside | Level held, range continues |
| Failure | Fake-outs on one side, then a close through the other | Resolved the opposite way |

![Figure 33.1. The 5 Dec ascending triangle (schematic): repeated ceiling sweeps, then a floor sweep and a snap back. No trigger fired, so no trade.](../images/triangle_schematic.png)

*Figure 33.1. The 5 Dec ascending triangle (schematic): repeated ceiling sweeps, then a floor sweep and a snap back. No trigger fired, so no trade.*

## Scenario planning: write plans A, B and C

- **A (expected):** close above 1,420 → buy 2.5, stop 1,395.
- **B (opposite):** close below 1,395 → no trade; watch 1,357–1,378.
- **C (extreme):** loses 1,322 → disaster stop fires; consider margin.

## After a failure

- Don't flip impulsively unless the opposite trade is also a written card.
- Don't revenge-trade or rewrite a rule after one failure; judge the card after 20–30 trades.
- Log it: a skipped trade with a correct rule is a good-process entry.
- Re-check the map: did the higher-timeframe picture change, or only the setup?

> **5 Dec:** four fake-outs above 1,415, then a close below the 1,395 floor (low 1,378.00, the same level as the morning's first sweep low 1,377.85). Plan B executed: no trade. Map still a post-capitulation range while 1,322 holds, but weakened.

## When a setup fails for everyone: edges that decay and edges that don't

A single setup can fail by chance. A whole class of setups can also stop paying because too many people run it. When anyone, or any AI, can find a pattern and code it in an afternoon, many bots trade it, they front-run one another, and the edge shrinks toward zero. This is alpha decay, and cheap automation speeds it up. Most published rules, including the sweep bands and stop formulas in this book, are not secret; their value comes from following them with discipline, not from others not knowing them.

Edges that come from someone else being forced to trade decay much more slowly, because they come from constraints rather than information. A crowd of bots placing stops in the same places creates the sweep that pays the other side.

| Kind of edge | Example | Does automation wear it away? |
|---|---|---|
| Pattern in price data | Indicator crossovers, chart setups, simple breakout rules | Yes, quickly: easy to find, easy to copy |
| Speed and information | Faster data, faster execution | Already gone for most individuals |
| Forced flows | Liquidations, stop pools, margin calls, funding resets, ETF rebalancing, treasury issuance | Slowly: the constraints that force the trade remain |
| Time horizon | Holding through drawdowns that funds with monthly reporting cannot sit through | Slowly: easy to code, hard to fund |
| Taking unwanted risk | Providing liquidity in a panic, holding through extreme fear | Slowly: easy to code, hard to keep doing |
| Survival | Sizing that avoids ruin (Chapters 22 and 23) | No; not a return edge, but it decides who stays to collect the others |

The practical shift is to change the question. Instead of asking which pattern predicts the price, ask who is forced to trade, when, and at what price. Examples are visible in advance: stop pools under well-tested lows, extreme funding, days of ETF outflows, central-bank dates that unwind carry trades, and treasury companies whose shares trade below the value of their coins (Chapter 39).

An individual's own edge usually sits in the slow-decaying rows: no client money, no deadline, a long view, and the willingness to hold. Leverage is what takes it away, because a liquidation price makes the holder one of the forced sellers. The more of a position sits where nobody can force a sale, the more of that edge is kept.

> **In one line.** If a strategy is easy to automate, assume it is already crowded. Look for the trades someone else is forced to make, and make sure you are not the one forced.
