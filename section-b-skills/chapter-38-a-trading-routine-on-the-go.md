# Chapter 38 · A trading routine on the go

Good decisions come from a fixed routine more than from screen time. The routine below fits a busy day: a few minutes in the morning, quick checks at hourly closes only when a setup is near, and a short weekly review. Everything else is alerts.

## 38.1 Daily routine (about 10 minutes)

1. **Survival first:** liquidation distance (≥20%), leverage vs cap (Leverage monitor), disaster stop in place.
1. **Map:** one line per timeframe (W / D / 4h / 1h). Note the daily close (08:00 SGT) and what changed.
1. **Levels:** mark the two nearest supports and resistances, and the current range edges.
1. **Plans A, B, C** for the day, each with a trigger judged on a close.
1. **Alerts:** set price alerts at each trigger and at the leverage-cap price. Then close the app.

## 38.2 During the day: alerts, not watching

- When an alert fires, wait for the setup's candle close before deciding.
- Read the setup card, check the pre-placement list, place orders with reduce-only exits, log the trade.
- If no alert fires, there is nothing to do. Most days are like that.

## 38.3 Danger windows: check before, not during

- Friday after the New York close and weekends (thin books; the 5 Dec crash came then).
- Major scheduled news (rate decisions, inflation data) and the first minutes after it.
- Before these: confirm the margin buffer, the disaster stop and the alerts; then step away.

## 38.4 Weekly review (about 30 minutes, at the weekend)

1. **Regime:** run the weekly regime checklist (Chapter 10); update the map.
1. **Journal:** close out trades, fill in MAE/MFE, mark rules followed; read the Stats sheet.
1. **Playbook:** update each card's status and example; note anything for the no-trade list.
1. **Leverage:** recompute the band trigger prices and refresh the alerts.
1. **Book:** add the week's lessons, Q&A and a framed chart of the key move.

## 38.5 Monthly

- Thesis check for the long-term core (the thesis card's 'wrong if' signals).
- Spot vs perp mix: step a long-term holding toward spot when cash or bounces allow.
- Rule changes only if the journal shows evidence over 20–30 trades.

## 38.6 A week on the calendar

| Day | Fixed tasks | Time |
|---|---|---|
| Monday | Read the weekly close (08:00 SGT); update the map and the plans | 20 minutes |
| Tuesday to Thursday | Morning routine; act only on alerts | 10 minutes a day |
| Friday | Morning routine; pre-weekend check: buffer at least 25%, crash ladder, alerts | 15 minutes |
| Saturday | Weekly review: journal, cards, regime, book notes | 30 minutes |
| Sunday | Nothing, unless an alert fires | 0 |
| Release days | Pre-event checklist the evening before (Chapter 22) | 10 minutes |

About two hours a week is enough for a swing-trading routine. More screen time rarely improves decisions; it mostly adds trades.

## 38.7 Designing alerts

| Alert | Example | If it fires |
|---|---|---|
| Trigger level | ETH above 1,590 | Wait for the 1-hour close; read the card |
| Invalidation level | ETH below 1,480 | Check the daily close rule at 08:00 |
| Margin | ETH below the price where the buffer reaches 25% | Run the leverage loop (Chapter 29) |
| BTC gate | BTC below 45,500 | Re-read every open ETH plan |
| Funding | Above +0.03% per 8 hours | Crowding note; consider trimming into strength |

Each alert needs a written 'if it fires' line. An alert without one is a notification, and notifications produce trades nobody planned.

## 38.8 The morning note

Three lines, written once, read whenever an alert fires:

- **Map:** 'W down, D turning, 4h range 1,508–1,590, 1h falling. BTC below its breakout level.'
- **Plans:** 'A: the 1,480–1,495 pullback zone holds; exit on a daily close below 1,480. B: close above 1,590, buy the retest. C: below 1,425, trend broken, no adds.'
- **Safety:** 'Buffer 28%; crash ladder in place; next event: none today.'

## 38.9 Trading from a phone

- Use a watch-only app for reading and a separate signer for orders, so a misplaced tap cannot send a transaction.
- Turn the screen to landscape for charts, and check the timeframe label before reading a candle.
- Confirm the order summary line by line: market, side, size unit, price, reduce-only (Chapter 19).
- Keep a written order list in a notes app, so you can check what should be open when the network is slow.

## 38.10 What to drop from the routine

- Watching 1-minute charts without a trigger nearby.
- Reading every headline; one summary a day is enough (Chapter 15).
- Checking the account balance more than once a day.
- Changing rules during the week; changes wait for the Saturday review.

## 38.11 The monthly review in detail

| Block | Questions | Output |
|---|---|---|
| Thesis (20 min) | Did any 'wrong if' signal move? (Chapter 41) | One line per signal: OK / watch / firing |
| Positions (10 min) | Spot versus perp mix; average funding paid; where is the power-curve step? | Next step and its price |
| Cards (15 min) | Expectancy per card; rules followed; regime fit | Status changes, if the sample justifies them |
| Costs (5 min) | Fees, funding and slippage as a share of equity | One number, compared with last month |
| Next month (10 min) | Events, trips, expected regime | Calendar entries and pre-set reminders |

## 38.12 When the routine breaks

- **Missed the morning check:** do it later in full; do not trade first and check after.
- **An alert fired while you were busy:** if the close has passed, the trigger is stale. Wait for the next setup.
- **Too many alerts in a week:** the levels are too close to price. Move them to the plan's real decision points.
- **Checking far more than planned:** a sign of a position that is too large for comfort. Reduce it until the routine is enough.

## 38.13 A week with a major event

| Day | Adjustment |
|---|---|
| Two days before | Note the expected move; check that no stop or liquidation sits inside twice that move |
| The evening before | Cancel entries that need a decision after filling; set alerts at the wick zone edges |
| Event day | Nothing by hand around the release; read the first 4-hour close |
| The day after | Read the daily close; resume the normal routine |

An event week adds about half an hour to the routine. It saves far more than that in avoided decisions made inside a spike.

> **5 Dec as an example:** the alert at 1,420 never fired on a close, the cancel at 1,395 did, and the correct action all afternoon was no action. The routine turns a stressful day into a handful of scheduled decisions.
