# Chapter 29 · More lessons from the second week

## 29.1 Funding is part of the cycle cost

By 14 December the position had paid about $183 in funding since it was opened, a few dollars every eight hours while funding stayed positive. It is small next to the stop costs but it never stops. Count it in the cost per cycle, check it at each sync, and note the periods when funding turns negative: then the longs are being paid to hold, which usually means the crowd has turned bearish.

## 29.2 Resting orders reserve margin

On Hyperliquid a resting buy reserves margin as soon as it is placed. With two bids open, the withdrawable balance fell to zero. That is useful: if the app refuses a new order, the margin rule is enforcing itself. Read the withdrawable figure as free room, and the liquidation price at the fill price as the real test.

## 29.3 The weekend exception, reviewed

On 11 December the 25% weekend rule was knowingly relaxed to 23.7% (journal row 19). The weekend low was ETH 1,410.55, so the buffer at the worst moment was still about 23%, and liquidation was never close. The exception worked this time, for a stated reason and with triggers written down. One good outcome does not make it the new rule; the review is what makes it a lesson rather than a habit.

## 29.4 Relative strength and the rotation temptation

ETH/SOL rose above 25 as SOL fell twice as fast in the risk-off move. Swapping the weak for the strong mid-move is a bet on mean reversion before any sign of it, and it moves the position into the bigger-wick asset before a weekend. Count total exposure, including coins held outside the trading account, as one position: in a hard flush they fall together. The weekly view later confirmed the gap: ETH +2.8% and SOL −6% for the week.

## 29.5 When macro replaces the narrative

The quantum story faded as plans for post-quantum upgrades arrived, but the selling did not stop: sticky US inflation (CPI held at 3.7%) and a stock sell-off took over the next day. The narrative was the spark; leverage and macro were the fuel. When one story ends, check what else is moving risk assets before concluding the pressure is gone.

## 29.6 Reading the weekly candle

The week to 14 December was BTC's first green week after nine red ones: open 46,404, high 51,104, low 45,621, close near 47,700. A small body with long wicks on both sides reads as indecision, not reversal: buyers defended the low, sellers the high. A losing streak ending is a change of tone; the sign of strength is still a close above 48,750.

## 29.7 Monitoring without handing over keys

- A scheduled hourly check compares prices with the written order levels and sends a phone alert. It only reads and reports; it never holds a key or places an order.
- Its limits: web prices can lag by minutes, an hourly check can miss a fast wick, and its levels go stale unless they are updated each time an order changes. Sync after every change.
- Position data from an explorer page that is built with JavaScript cannot be read by simple fetch tools. A read-only panel in your own app, with the address kept on the device, is the cleaner route.
- The next step is a close-based stop bot on a small server you control, using an agent key that can trade but not withdraw: it automates 'decide on closes' and works while you sleep.
- Your own monitor can hit an exchange rate limit when it refreshes too often. A 'could not read orders' message after many quick refreshes is usually that, not a problem with the wallet.

## 29.8 Small samples, again

Ten level breaks, one week, one regime. The 9:1 ratio and the shallow up-sweeps are useful working numbers, not laws. Keep logging every sweep, breakdown and rotation in the journal; the numbers become trustworthy only as the count grows across different regimes.

> **In one line.** Count every cost, check margin at the fill price, review each exception, and keep counting until the numbers deserve trust.
