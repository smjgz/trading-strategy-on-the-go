# Chapter 18 · Order hygiene: lessons from real mistakes

Most of the expensive moments in this book's trade log were not bad market calls. They were orders that did something other than intended. Each lesson below happened at least once.

| What happened | Why | The rule |
|---|---|---|
| A de-risk limit was placed without reduce-only | A sell that is not reduce-only can open or add to a short | Every de-risk and exit order is reduce-only |
| A take-profit placed ahead of an unfilled entry could have closed core ETH | Reduce-only orders act on the whole position, not on 'this trade' | Use linked entry brackets: the exits exist only after the entry fills |
| A new stop showed up as a standalone order, not in its bracket | An app bug split the link | After placing, check the order sits under its 'entry + stop' group; if not, cancel and re-place |
| Moving a stop broke the bracket link | Editing an order can detach it | After any edit, re-check the grouping |
| Stops could add up to more than the position after a fill | Ladders, brackets and trades all share one position | Stops total = position − unstopped core; recount after every fill |
| A short on ETH would have trimmed the ETH core | Positions net per asset on the same account | Hedges and shorts go on another market or an isolated account |
| A partial fill left a full-size stop | The stop size does not shrink with the fill | On a partial fill, resize the stop to the filled amount |

## 18.1 Order types in a cascade

- **Stop-market** always fills, but can slip in a fast market. Use it for deep ladder layers, where not filling is the disaster.
- **Stop-limit** controls price but can be skipped when price gaps through. Use it only where missing the fill is acceptable.
- **Placeholder take-profits** (for example far above price) are fine when the app requires a field, but write down that they are placeholders.

## 18.2 A 30-second check after placing anything

1. Side, size and price are what you meant.
1. Reduce-only is on for every exit.
1. Brackets show as one linked group.
1. Stops total = position − unstopped core.
1. Liquidation is still at least 20% away and below the lowest stop by at least 10%.

> **In one line.** The order you placed is the trade you have, not the one you intended: check it every time.
