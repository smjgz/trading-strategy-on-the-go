# Chapter 19 · Order hygiene: lessons from real mistakes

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

## 19.1 Order types in a cascade

- **Stop-market** always fills, but can slip in a fast market. Use it for deep ladder layers, where not filling is the disaster.
- **Stop-limit** controls price but can be skipped when price gaps through. Use it only where missing the fill is acceptable.
- **Placeholder take-profits** (for example far above price) are fine when the app requires a field, but write down that they are placeholders.

## 19.2 A 30-second check after placing anything

1. Side, size and price are what you meant.
1. Reduce-only is on for every exit.
1. Brackets show as one linked group.
1. Stops total = position − unstopped core.
1. Liquidation is still at least 20% away and below the lowest stop by at least 10%.

## 19.3 A taxonomy of order errors

| Error | Example | Guard |
|---|---|---|
| Unit | Typing a dollar amount into a field measured in coins | Read the unit next to the size field before every order |
| Side | A sell placed as a buy while closing | Say the order aloud: 'sell 1.25 ETH, reduce-only, at 1,520' |
| Market | The stock perp on one builder exchange instead of another, or spot instead of perp | Check the full market name, including its prefix |
| Leverage | Changing leverage for a new order changes it for the whole position | Change leverage only on purpose, and re-check liquidation after |
| Margin mode | Isolated chosen where cross was meant, or the reverse | Know which mode each position uses; write it in the plan |
| Stale order | A bid from an old plan fills after the plan has changed | Cancel orders when the plan that created them changes |
| Event | Orders left resting through a data release or a weekend without a review | Review all open orders before events and before going offline |

## 19.4 The order inventory

Once a week, and before any trip, list every open order with the reason it exists. An order without a reason is cancelled.

| Order | Purpose | Plan it belongs to | Still valid? | Action |
|---|---|---|---|---|
| BUY 1.25 @ 1,490 | Wick buy in the uptrend | Power-curve add with a close-based exit | Yes, while the trend holds | Keep |
| Close 5.0 below 1,031 | Crash stop | Survival ladder | Yes | Keep |
| SELL 1.25 @ 1,620 | Range-top sell | Old range plan | No, the range broke | Cancel |

## 19.5 Automation hygiene

- **Use an agent key with trading rights only,** never one that can withdraw funds, and keep it on one machine.
- **Test with minimum size** on the real venue before running any script with real size.
- **Build in a kill switch:** one command that cancels all orders and stops the script.
- **Log every order the script sends** with the reason, so a strange fill can be traced.
- **Set limits in the code:** maximum order size, maximum position, maximum orders per minute.

## 19.6 When a mistake happens

1. **Stop placing orders.** Do not try to trade your way out of an error.
1. **Measure the exposure now:** position size, liquidation price, open orders.
1. **Fix the exposure first,** back to what the plan intended, even at a small cost.
1. **Then find the cause** and add a line to the table at the top of this chapter.
1. **Record the cost in the journal** as an execution error, separate from market losses.

## 19.7 Pre-flight checks by order type

| Order | Check before sending | Check after it shows |
|---|---|---|
| Entry limit | Price on the right side of the market (a buy below price); post-only if you want maker | It rests, not filled at once by accident |
| Market entry | Size unit; slippage cap | Average fill against your decision price |
| Stop | Reduce-only; trigger below price for a long; size = the piece it protects | It appears in the right bracket or group |
| Take-profit | Reduce-only; size; not ahead of an unfilled entry | It closes only the intended piece |
| Leverage change | It applies to the whole position | New liquidation price |
| Cancel | The right order (several may look alike) | The rest of the bracket still exists |

## 19.8 Labels and notes

- **Keep a written order list** next to the venue's: order, size, price, purpose, the plan it belongs to. When the app is slow or shows something odd, the list says what should be there.
- **Use the journal's setup name** in the note field when the venue allows it, so fills can be matched to plans.
- **Record every change:** time, old price, new price, reason. Most hygiene mistakes start with an edit nobody wrote down.

## 19.9 When the app and the venue disagree

Wallet and dashboard apps read the venue's data and present it their own way. If a number looks wrong, such as a balance that moves without a trade or an order missing from a list, check the venue's own interface or explorer before acting. A display difference is an app question; a real difference is a position question. Fix the position only after you know which it is.

| Symptom | Likely cause | Check |
|---|---|---|
| Balance changes with no trade | Unrealised profit and loss and funding are included | Compare with the venue's account value |
| 'Held' larger than margin used | The venue reserves a minimum share of notional, plus margin for open orders | Read the venue's margin rules |
| An order missing | Rate limit or a failed refresh | Reload once; check the explorer |
| Liquidation price differs | Different formula or stale price | Use the venue's figure |

> **In one line.** The order you placed is the trade you have, not the one you intended: check it every time.
