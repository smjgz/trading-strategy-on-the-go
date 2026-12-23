# Card 8 · Range rotation (sweep bids and up-sweep sells)

|  |  |
|---|---|
| Status | Live from 12 Dec 2026 (0 completed round trips) |
| Regime | Range only: both edges tested and swept, no daily close outside |
| Sells | Reduce-only limits laddered just above the range high and the nearest round number (up-sweeps are shallow: start ~0.2–0.5% above the high) |
| Bids | Linked brackets laddered across the sweep band under the range low (~0.5–1.5%, more on weekends), stop beyond the whole zone; margin room checked at the fill price |
| Order | Sell first when margin is tight; rebuy after the sell fills; keep part of each rebuy when rebuilding size |
| Exit the regime | Daily close above the range after a sell: buy back at once. 4h close below the zone with BTC: cancel unfilled bids, breakdown mode |
| Review | Log every fill and miss; recalibrate the bands from the journal, not from one sweep |
