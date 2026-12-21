# Chapter 35 · Building your trading playbook

A playbook is a short list of setups you trade, each written as a one-page card with exact rules. If a trade does not match a card, you do not take it. The journal then scores each card, so the playbook improves with evidence rather than feelings.

## 35.1 Why a playbook

- Decisions are made **before** the market moves, when you are calm.
- Every trade gets a setup name, so the journal can compute expectancy per setup.
- It removes action bias: no card, no trade.

## 35.2 What every card contains

1. **Name** (exactly as written in the journal's Setup column).
1. **Context:** regime and higher-timeframe conditions where it applies.
1. **Timeframe** the setup is judged on.
1. **Trigger:** the exact event, judged on a close.
1. **Entry, stop, targets:** where, from structure.
1. **Size:** risk budget and the liquidation guardrail.
1. **Management:** how the stop moves and how to scale out.
1. **Do not take if:** the conditions that cancel it.
1. **Example:** a real chart from your log.
1. **Stats:** trades, win rate, expectancy, from the journal.

## 35.3 Maintaining it

- Start with 3–4 setups. Fewer setups traded well beat many traded badly.
- Review each card after 20–30 trades. Negative expectancy after a fair sample: fix it or retire it.
- Add a new card only after you have seen the pattern repeatedly and written rules for it.
- Keep a **no-trade list** as well: situations where you stay flat.

## 35.4 A complete card: range sweep and reclaim

| Field | Rule |
|---|---|
| Context | Daily chart in a range (Chapter 8); the level has been tested at least twice; BTC not breaking down |
| Timeframe | 1-hour for the trigger, daily for the range |
| Trigger | A wick below the range low, then a 1-hour close back above it within four hours |
| Entry | Limit at the reclaimed level, or at the close if it is within 0.3% of the level |
| Stop | Below the sweep low, plus the larger of 0.5 × 1-hour ATR and 0.5% |
| Targets | First at the middle of the range (half); second just under the range high |
| Size | 1R = 1% of equity; liquidation at least 20% below the stop |
| Management | Stop to break-even after the first target; exit on a 4-hour close back below the level |
| Do not take if | Volume rises through the low and open interest rises (a real break); within 2 hours of a major release; BTC below its own range low |
| Example | ETH, 18 December 2026: a sweep to about 1,420 was reclaimed within hours; the range high near 1,520 was the target |
| Stats | Trades 0 / win rate — / expectancy — (new card) |

## 35.5 A second card: breakout retest

| Field | Rule |
|---|---|
| Context | A range of at least two weeks on the daily chart; BTC at or above its own level |
| Trigger | A daily close above the range high on above-average volume |
| Entry | Resting bids across the retest zone: from the old range high down to about 1.5% below it |
| Stop | Below the zone the breakout came from, plus the sweep buffer (Chapter 19) |
| Targets | The measured move (range height added to the breakout level); trail the rest under 4-hour higher lows |
| Do not take if | BTC fails at its own level (Chapter 12); funding above +0.03% per 8 hours |
| Cancel if | A daily close back inside the old range |

## 35.6 The no-trade list

- The middle third of a range.
- The hour before and the half hour after a major release.
- Any setup where the stop must sit inside the normal sweep depth to keep the size you want.
- After two stop-outs in one day.
- When the alert fired but you cannot watch the next close.
- When BTC and the coin disagree for hours (Chapter 12).

## 35.7 Keeping score per card

| Card | Trades | Win rate | Average R | Expectancy | Last review | Status |
|---|---|---|---|---|---|---|
| Range sweep and reclaim | 24 | 50% | +1.1R / −1.0R | +0.05R | Dec 2026 | Testing (small size) |
| Breakout retest | 11 | 45% | +2.0R / −1.0R | +0.35R | Dec 2026 | Testing |
| Counter-trend bounce | 18 | 39% | +1.2R / −1.0R | −0.14R | Nov 2026 | Retired |

The figures in this table are an example of the format, not results. With the sample sizes shown, none of them is proof of anything (Chapter 24); they decide size and attention, not belief.

## 35.8 The life of a card

| Stage | Size | Moves on when |
|---|---|---|
| Draft | Paper only | The pattern has been seen and written down at least five times |
| Testing | Quarter size | Twenty trades with rules followed |
| Active | Full size | Stays while expectancy after costs is positive over the last 30–50 trades |
| Under review | Half size | Expectancy turns negative, or the market regime it was built for ends |
| Retired | None | Can return as a draft if the regime comes back |

## 35.9 When two cards disagree

A range card may say buy the sweep while a breakdown card says the range is failing. Decide in advance which timeframe wins: the card built on the higher timeframe takes priority, and if both are on the same timeframe, the risk-reducing action wins. Write the rule on both cards.

## 35.10 A third card: pullback in an uptrend

| Field | Rule |
|---|---|
| Context | Daily chart making higher highs and higher lows; price above a rising 20-day average |
| Trigger | A pullback to the last breakout level or the 20-day average, then a 4-hour close back up |
| Entry | Resting bids in the pullback zone; or at the trigger close |
| Stop | Below the last higher low, plus the buffer |
| Targets | The previous high (half); trail the rest under 4-hour higher lows |
| Do not take if | The pullback closes below the last higher low; funding above +0.03% per 8 hours; BTC below its own trend line |

> Your starter playbook is in Section C. Its setup names match the journal's Stats sheet, so every logged trade scores its card automatically.
