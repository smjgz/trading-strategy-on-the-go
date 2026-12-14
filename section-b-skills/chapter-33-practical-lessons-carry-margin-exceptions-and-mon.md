# Chapter 33 · Practical lessons: carry, margin, exceptions and monitoring

## 33.1 Funding is a rent that never stops

A perp position pays or receives funding every few hours for as long as it is open. At a modest +0.005% per 8 hours, a 37,000 USDC position pays about 5–6 USDC a day: small next to a stop-out, but it never stops, and it rises exactly when the market is euphoric. Count it in the cost of holding, check it at every review, and note when it turns negative: then longs are being paid to hold, which usually means the crowd has turned bearish (Chapter 24).

## 33.2 Resting orders reserve margin

On most venues, including Hyperliquid, a resting buy reserves margin as soon as it is placed. With a few bids open, the withdrawable balance can fall to zero. That is useful information: if the venue refuses a new order, the margin limit is enforcing itself. Read the withdrawable figure as free room, and the liquidation price at the fill price as the real test.

## 33.3 Exceptions to your own rules

1. **Write the exception before acting:** which rule, by how much, and why now.
1. **Attach triggers that end it:** a price, a time or an event at which you return to the rule.
1. **Review it afterwards.** Did the worst moment stay inside the hard limit? Would you take it again?
1. **One good outcome is not a new rule.** Change the rule only on repeated evidence (Chapter 21).

Case 5 has a worked example: a weekend margin rule relaxed from 25% to about 24%, with written triggers, reviewed on the Monday.

## 33.4 Relative strength and the rotation temptation

In a risk-off move the higher-beta coin usually falls further, and the ratio between two coins can move several percent in a day. Swapping the weak coin for the strong one mid-move is a bet on mean reversion before any sign of it, and it moves money into the bigger-wick asset just before thin hours. Count total exposure, including coins held outside the trading account, as one position: in a hard flush they fall together (Chapter 25).

## 33.5 When macro replaces the narrative

In December 2026 the quantum-security story faded as concrete upgrade plans arrived, but the selling did not stop: sticky US inflation and a stock sell-off took over the next day. The narrative was the spark; leverage and macro were the fuel. When one story ends, check what else is moving risk assets before concluding the pressure is gone (Chapters 11 and 12).

## 33.6 Reading a weekly candle

A week with a small body and long wicks on both sides reads as indecision, not reversal: buyers defended the low and sellers defended the high. BTC's week to 14 December 2026 was one: the first green week after nine red ones, but with a spike high near 51,100 and a sweep low near 45,600. A losing streak ending is a change of tone; the sign of strength is a close above the level that capped the range.

## 33.7 Monitoring without handing over keys

- A scheduled check that compares prices with written order levels and sends a phone alert is cheap and useful. It should only read and report: it never holds a key or places an order.
- Its limits: web prices can lag by minutes, an hourly check can miss a fast wick, and its levels go stale unless they are updated each time an order changes.
- A close-based stop bot on a server you control, using an agent key that can trade but not withdraw, can automate 'decide on closes' while you sleep. Build and test it before trusting it with size.
- A dashboard that refreshes too often can hit an exchange's rate limit. A 'could not read orders' message after many quick refreshes is usually that, not a problem with the wallet.

## 33.8 Small samples, again

A week of sweeps, one regime, ten level breaks: useful working numbers, not laws. Keep logging every sweep, breakdown and rotation; the numbers become trustworthy only as the count grows across different regimes.

> **In one line.** Count every cost, check margin at the fill price, review each exception, and keep counting until the numbers deserve trust.
