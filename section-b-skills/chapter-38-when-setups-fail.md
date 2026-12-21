# Chapter 38 · When setups fail

## 38.1 Failure is part of the plan

Good setups still fail 30–50% of the time. The playbook makes failures cheap (a pre-defined loss) or free (no entry because the trigger never fired). On 5 Dec the close rule cost nothing; buying a poke at 1,415–1,419 would have cost ~30–40 points per ETH.

## 38.2 A failed pattern is a signal the other way

Traders who positioned for the pattern are trapped; their stops beyond the opposite side become fuel. *From failed moves come fast moves.*

|  | What happens | What it tells you |
|---|---|---|
| Breakout | Close beyond, holds the retest | Pattern worked |
| Fake-out (sweep) | Pokes beyond, closes back inside | Level held, range continues |
| Failure | Fake-outs on one side, then a close through the other | Resolved the opposite way |

![Figure 38.1. The 5 Dec ascending triangle (schematic): repeated ceiling sweeps, then a floor sweep and a snap back. No trigger fired, so no trade.](../images/triangle_schematic.png)

*Figure 38.1. The 5 Dec ascending triangle (schematic): repeated ceiling sweeps, then a floor sweep and a snap back. No trigger fired, so no trade.*

## 38.3 Scenario planning: write plans A, B and C

- **A (expected):** close above 1,420 → buy 2.5, stop 1,395.
- **B (opposite):** close below 1,395 → no trade; watch 1,357–1,378.
- **C (extreme):** loses 1,322 → disaster stop fires; consider margin.

## 38.4 After a failure

- Don't flip impulsively unless the opposite trade is also a written card.
- Don't revenge-trade or rewrite a rule after one failure; judge the card after 20–30 trades.
- Log it: a skipped trade with a correct rule is a good-process entry.
- Re-check the map: did the higher-timeframe picture change, or only the setup?

> **5 Dec:** four fake-outs above 1,415, then a close below the 1,395 floor (low 1,378.00, the same level as the morning's first sweep low 1,377.85). Plan B executed: no trade. Map still a post-capitulation range while 1,322 holds, but weakened.

## 38.5 When a setup fails for everyone: edges that decay and edges that don't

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

The practical shift is to change the question. Instead of asking which pattern predicts the price, ask who is forced to trade, when, and at what price. Examples are visible in advance: stop pools under well-tested lows, extreme funding, days of ETF outflows, central-bank dates that unwind carry trades, and treasury companies whose shares trade below the value of their coins (Chapter 44).

An individual's own edge usually sits in the slow-decaying rows: no client money, no deadline, a long view, and the willingness to hold. Leverage is what takes it away, because a liquidation price makes the holder one of the forced sellers. The more of a position sits where nobody can force a sale, the more of that edge is kept.

## 38.6 Five ways a trade fails

| Failure | What happened | Cost | Response |
|---|---|---|---|
| No trigger | Price never confirmed | Nothing | Log it as a correct skip |
| Fake trigger | The close confirmed, then reversed | Usually the full 1R | Normal; judged over 20–30 trades |
| Slow death | Price neither works nor stops out | Fees, funding, attention | Time stop: exit if no progress in a set number of candles |
| Gap through the stop | Price jumped past the stop on news or at a weekend open | More than 1R | Smaller size before events; wider stop with smaller size |
| Plan broken | Entry outside the card, or stop moved | Unknown, often large | Journal as an execution error (Chapter 18) |

## 38.7 Time stops

A setup that has not worked within its expected time is weaker than one that has. For a 1-hour trigger, about 12 to 24 candles is a reasonable limit; for a daily setup, one to two weeks. If neither the target nor the stop has been reached by then, close at least half. The capital and attention are worth more in the next setup.

## 38.8 A failed breakout, read in real time

On 19 December 2026 BTC broke above 46,483, the top of its range, and ETH followed through 1,530 to 1,590. Two days later both had given it back. The failure showed in steps.

| When | What happened | What it said |
|---|---|---|
| 19 Dec | BTC through 46,483; ETH through 1,530 to 1,590 | Breakout under way |
| 20 Dec | ETH swept 1,583, then fell to 1,508 in a day | Wicks on both sides: the range was not done |
| 21 Dec, 08:00 SGT | BTC's daily close back below 46,483; ETH's still above 1,520 | BTC's breakout failed; ETH's on watch |
| 21 Dec, morning | ETH below 1,513, new lows for the move | The alt rally without the leader was fading (Chapter 12) |

The lesson is the order of evidence. The wick told you the range was still active, the leader's close told you its breakout had failed, and only then did the follower lose its own levels. Each step allowed a smaller, cheaper decision than waiting for all of them.

## 38.9 Re-entering after a stop

- **Allowed** when the card's trigger fires again from scratch, with a new stop and a fresh size calculation.
- **Not allowed** on the same candle or within the hour, and not at a larger size 'to make it back'.
- **A third attempt** on the same level in a day is a sign the level is not working: stop for the day.

## 38.10 A plan template for every setup

| Plan | Condition | Action | Invalidates when |
|---|---|---|---|
| A (expected) | The trigger closes as planned | Enter, stop, targets from the card | A close back through the level |
| B (opposite) | The other side of the range breaks on a close | No long; consider the opposite card if one exists | A reclaim within four hours |
| C (extreme) | A crash through the higher-timeframe low | Only the crash ladder and margin rules act | Daily close back above the low |
| D (nothing) | Neither side triggers | Nothing; review tomorrow | — |

> **In one line.** If a strategy is easy to automate, assume it is already crowded. Look for the trades someone else is forced to make, and make sure you are not the one forced.
