# Chapter 41 · Practical lessons: carry, margin, exceptions and monitoring

## 41.1 Funding is a rent that never stops

A perp position pays or receives funding every few hours for as long as it is open. At a modest +0.005% per 8 hours, a 37,000 USDC position pays about 5–6 USDC a day: small next to a stop-out, but it never stops, and it rises exactly when the market is euphoric. Count it in the cost of holding, check it at every review, and note when it turns negative: then longs are being paid to hold, which usually means the crowd has turned bearish (Chapter 27).

## 41.2 Resting orders reserve margin

On most venues, including Hyperliquid, a resting buy reserves margin as soon as it is placed. With a few bids open, the withdrawable balance can fall to zero. That is useful information: if the venue refuses a new order, the margin limit is enforcing itself. Read the withdrawable figure as free room, and the liquidation price at the fill price as the real test.

## 41.3 Exceptions to your own rules

1. **Write the exception before acting:** which rule, by how much, and why now.
1. **Attach triggers that end it:** a price, a time or an event at which you return to the rule.
1. **Review it afterwards.** Did the worst moment stay inside the hard limit? Would you take it again?
1. **One good outcome is not a new rule.** Change the rule only on repeated evidence (Chapter 24).

Case 5 has a worked example: a weekend margin rule relaxed from 25% to about 24%, with written triggers, reviewed on the Monday.

## 41.4 Relative strength and the rotation temptation

In a risk-off move the higher-beta coin usually falls further, and the ratio between two coins can move several percent in a day. Swapping the weak coin for the strong one mid-move is a bet on mean reversion before any sign of it, and it moves money into the bigger-wick asset just before thin hours. Count total exposure, including coins held outside the trading account, as one position: in a hard flush they fall together (Chapter 28).

## 41.5 When macro replaces the narrative

In December 2026 the quantum-security story faded as concrete upgrade plans arrived, but the selling did not stop: sticky US inflation and a stock sell-off took over the next day. The narrative was the spark; leverage and macro were the fuel. When one story ends, check what else is moving risk assets before concluding the pressure is gone (Chapters 14 and 15).

## 41.6 Reading a weekly candle

A week with a small body and long wicks on both sides reads as indecision, not reversal: buyers defended the low and sellers defended the high. BTC's week to 14 December 2026 was one: the first green week after nine red ones, but with a spike high near 51,100 and a sweep low near 45,600. A losing streak ending is a change of tone; the sign of strength is a close above the level that capped the range.

## 41.7 Monitoring without handing over keys

- A scheduled check that compares prices with written order levels and sends a phone alert is cheap and useful. It should only read and report: it never holds a key or places an order.
- Its limits: web prices can lag by minutes, an hourly check can miss a fast wick, and its levels go stale unless they are updated each time an order changes.
- A close-based stop bot on a server you control, using an agent key that can trade but not withdraw, can automate 'decide on closes' while you sleep. Build and test it before trusting it with size.
- A dashboard that refreshes too often can hit an exchange's rate limit. A 'could not read orders' message after many quick refreshes is usually that, not a problem with the wallet.

## 41.8 Small samples, again

A week of sweeps, one regime, ten level breaks: useful working numbers, not laws. Keep logging every sweep, breakdown and rotation; the numbers become trustworthy only as the count grows across different regimes.

## 41.9 Margin arithmetic on one card

| Quantity | Formula (long, cross margin) | Example: 10 ETH, entry 1,500, equity 4,000 |
|---|---|---|
| Notional | Size × price | 15,000 |
| Effective leverage | Notional ÷ equity | 3.75× |
| Liquidation (approx.) | (Notional − equity) ÷ (size × (1 − maintenance)) | 11,000 ÷ 9.8 ≈ 1,122 |
| Buffer | (Price − liquidation) ÷ price | about 25% |
| Liquidation move per 1,000 USDC added | 1,000 ÷ (size × (1 − maintenance)) | about 102 |
| Liquidation move per 1 ETH sold | Recompute with size − 1 at the sale price | about −45 at 1,500 |

The maintenance margin used here is 2%; it differs by venue and position size. The approximation ignores funding and fees, which is why the real liquidation price drifts a little each day (Chapter 27).

## 41.10 Records for later

- Export trade history and funding payments monthly; venues keep them, but not always in a usable form or forever.
- Keep the journal and the exports together, with the month in the file name.
- Rules on how trading gains, funding and staking are taxed differ by country and change; keep records good enough for an adviser to work from.

## 41.11 Venue risk is part of the position

| Risk | Example | Mitigation |
|---|---|---|
| Platform failure or freeze | Withdrawals paused during stress | Keep only working margin on any one venue |
| Smart-contract or bridge bug | Funds stuck or lost in transit | Use established bridges; test with small amounts |
| Oracle error | A wrong price triggers liquidations | Wide buffers on newer or thinner markets |
| Rule changes | Leverage limits or fees changed overnight | Read venue announcements in the weekly review |

## 41.12 Checking an app's numbers

A wallet or dashboard app shows the venue's data through its own calculations. One example from December 2026: a wallet showed a 'held' amount that seemed to count margin twice. The venue's rules explained it: it holds the larger of the margin used and a minimum share of the position's value, plus margin for resting orders. The app was right and the first reading was wrong.

1. Write down the numbers that look wrong, with the time.
1. Compare with the venue's own interface or explorer at the same moment.
1. Read the venue's documentation for how the number is defined.
1. Only then decide whether the issue is the app, the reading or the position.

## 41.13 The lessons on one page

| Lesson | Rule it became | Chapter |
|---|---|---|
| Stops at obvious levels were swept again and again | Decide on closes; stops beyond the whole sweep zone | 19 |
| Bids at the edge of a band missed by a few points | Bid in the middle of the band | 20 |
| Funding and fees moved liquidation with no trade | Recompute liquidation weekly | 27 |
| A reserve in another coin fell with the position | Keep the reserve in stablecoins | 28 |
| One good outcome tempted a rule change | Change rules only on samples | 24 |
| An app number looked wrong | Check the venue before acting | 37 |
| Alt rallies faded when BTC failed | Check BTC's level before adding | 12 |

## 41.14 Three questions before breaking any rule

1. **What is the worst outcome if I am wrong,** in money and in buffer, and is it inside the hard limits?
1. **What will tell me I am wrong,** and is that written as an order or an alert, not as a hope?
1. **Would I make the same exception for someone else's account,** on the evidence I have now?

If any answer is unclear, the rule stands. Most exceptions that end well were small, written and short; most that end badly were none of those.

> **In one line.** Count every cost, check margin at the fill price, review each exception, and keep counting until the numbers deserve trust.
