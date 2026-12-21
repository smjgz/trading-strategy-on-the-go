# Chapter 38 · Trading while travelling

This book was written on the go, and its last chapters were finished the day before a trip. Being away is a risk of its own: slow connections, odd hours, tiredness, and no chance to fix a mistake quickly. The answer is to make the position safe enough that it does not need you.

## 38.1 Before you leave

1. **Orders that work alone.** Every protective order is reduce-only and in place; every bracket is checked as linked (Chapter 18).
1. **Cancel what you cannot manage.** Entries that would need a decision after filling are cancelled.
1. **A bigger buffer.** Liquidation at least 25% away before weekends, trips and big events.
1. **The 24-hour test.** If you cannot connect for a full day, does the position survive a 25% fall with the stops firing on the way? On 8 December, with 23 ETH and liquidation ~1,043, a 25% fall from 1,434 reaches ~1,075: the ladder fires first and liquidation is not reached.
1. **A few alerts, each with a written if-then.** For example: daily close above 1,540 → place R1; touch of 1,220 → check the ladder fired.
1. **The event calendar in your time zone.** A US Fed decision lands around 03:00 in Singapore.
1. **Access.** Authenticator app and backup codes reachable, phone charged, a data plan that works where you are going.

## 38.2 While away

- Check at fixed times (for example after the 08:00 daily close), not on every notification.
- No new tactical trades. Only act on alerts that have a written if-then.
- No signing on public Wi-Fi; no new apps or links from messages, especially ones that mention urgent 'migrations' or security problems.
- Tired, rushed or emotional: do nothing. The orders already in place are the plan.

## 38.3 Key times where you are going

| Event (UTC) | Singapore | Tokyo | London (winter) | New York (winter) |
|---|---|---|---|---|
| Daily close (00:00) | 08:00 | 09:00 | 00:00 | 19:00 (previous day) |
| Weekly close (Monday 00:00) | Monday 08:00 | Monday 09:00 | Monday 00:00 | Sunday 19:00 |
| US data (13:30) | 21:30 | 22:30 | 13:30 | 08:30 |
| Fed decision (19:00) | 03:00 (next day) | 04:00 (next day) | 19:00 | 14:00 |
| Options expiry (Friday 08:00) | 16:00 | 17:00 | 08:00 | 03:00 |

Add one hour where daylight saving applies. Writing the two or three times that matter in local time before the trip saves a lot of mental arithmetic when tired.

## 38.4 The 24-hour test, worked

A trader leaves with 10 ETH long at 1,500, 4,000 USDC of equity, liquidation near 1,120 and crash stops of 2.5 ETH each at 1,300, 1,250, 1,200 and 1,150.

| Scenario | Price | What happens without you | Result |
|---|---|---|---|
| Normal day | ±5% | Nothing fires | Safe |
| Deep weekend wick | −15% to 1,275 | First stop fires; 7.5 ETH left; liquidation falls to about 1,050 | Safe, one layer used |
| Crash | −25% to 1,125 | All four layers fire before liquidation | Position closed by the ladder, not liquidated |

The test passes when the worst plausible day ends with the plan's orders, not the exchange's liquidation engine. If it does not pass, reduce size or add margin before leaving, not from the airport.

## 38.5 Security on the road

- **Never travel with the written seed phrase.** The signer travels; the backup stays home, in a safe place.
- **Protect the phone number.** Ask your carrier for a SIM-change lock; use an authenticator app, not SMS, for exchange logins.
- **Use your own data connection** (eSIM or hotspot) for signing; public Wi-Fi only for reading.
- **Assume shoulder-surfing.** No PINs or balances on screen in public places.
- **Plan for a lost phone:** know how to freeze exchange accounts and revoke agent keys from another device.

## 38.6 Coming back

1. Read what filled while you were away and why.
1. Re-size every stop to the position that now exists.
1. Restore normal buffers and alerts; remove travel-only orders.
1. Write one line in the journal about what the trip setup did well or badly.

## 38.7 Three trip profiles

| Trip | Positions | Orders | Checks |
|---|---|---|---|
| A weekend away | Unchanged if the buffer is at least 25% | Crash ladder; cancel tactical entries | Once a day, after the daily close |
| A week abroad | Trim to a buffer of 30% or more | Crash ladder; resting bids only if safe after filling | Once a day; skip if tired |
| Long flight or no connection for a day | Buffer of 30–35% | Crash ladder only | Before boarding and after landing |

## 38.8 A one-page trip plan

| Item | Fill in before leaving |
|---|---|
| Dates and time zones | Where the daily close and any release fall in local time |
| Position and buffer | Size, liquidation, buffer; the 24-hour test passed? |
| Orders left open | Each with its purpose |
| Alerts | Each with a written 'if it fires' |
| Devices | Signer, phone, charger, backup codes; what stays home |
| If the phone is lost | Steps to freeze accounts and revoke keys from another device |
| Return checklist | 36.6 |

## 38.9 If something goes wrong while away

| Situation | Do | Do not |
|---|---|---|
| A crash while you sleep | Read what fired; check the buffer at today's price | Re-buy immediately to 'get back in' |
| An exchange outage | Wait; check status pages; your orders may still be live | Try to replace orders on another venue in a hurry |
| A message about an urgent wallet migration | Ignore it; check only official channels | Click links or sign anything |
| Poor connection at a decision point | Leave things as planned | Sign transactions on public Wi-Fi |

The common thread is that the plan made at home, calm and rested, is better than a decision made in an airport. The trip plan exists so that nothing important needs deciding while away.

## 38.10 What to pack

| Item | Why |
|---|---|
| Hardware signer or signing phone | Orders and transfers still need your signature |
| Charger and a small power bank | A flat signer at the wrong moment is a missed decision |
| Authenticator app with backup codes stored separately | Exchange logins without SMS |
| A printed or offline copy of the trip plan | Readable without a connection |
| An eSIM or local data plan | Signing on your own connection |
| Not the seed phrase | It stays home, in its safe place |

The list is short on purpose. Everything on it supports the one rule of travel: the plan was made before leaving, and the trip only needs to carry it out.

A last check at the door: open the venue once more, compare the open orders with the trip plan, and confirm the liquidation price at today's price. If anything differs from the plan, fix it now or reduce the position. Leaving with a mismatch is how a calm trip turns into a stressful one.

> **In one line.** Before you leave, make the position safe without you; while away, act only on decisions you wrote down in advance.
