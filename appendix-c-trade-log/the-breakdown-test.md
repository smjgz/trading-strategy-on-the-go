# The breakdown test

14–16 December: the sweep bids fill and the second leg down begins (Case 6).

| When | Action | Price | ETH left | Liquidation after |
|---|---|---|---|---|
| 14–15 Dec, overnight | Sweep bids filled: 1.0 at 1,404 and 1.0 at 1,397 (ETH swept to 1,365.05; BTC to 45,030) | 1,404 / 1,397 | 27 | 1,108.59 |
| 15 Dec ~08:10 | The two 1,352 stops merged into one 2.0 ETH stop at 1,343 (new low minus 1.5%); sells S1 and S2 set reduce-only | Resting | 27 | 1,108.6 |
| 15 Dec 12:00 | 4h close: BTC below 45,600 and ETH below 1,385, breakdown rule met. Retest sell planned at ~1,393; never reached | — | 27 | 1,108.6 |
| 15 Dec ~15:00 | BTC new low 43,656 (later 43,625), ETH 1,352, buffer ~18%. Chose the 1,343 stop over a market sale (~$26 difference) | — | 27 | 1,108.6 |
| 16 Dec, overnight | ETH held ~1,350 for the third time, then ran to 1,423.24. No take-profit on the sweep bids: exit missed | — | 27 | 1,108.9 |
| 16 Dec 12:40 | ETH 1,406, buffer ~21%. Holding; the 2 extra ETH to be sold into 1,418–1,423 while BTC is below 45,030 | — | 27 | 1,108.9 |

## The plan now

Written on 16 December, after Case 6. It keeps the plan above and adds the sweep-layer rules.

| Item | Plan |
|---|---|
| Position | 27 ETH, liquidation ~1,109 (~21% away). Goal unchanged: back to 40 ETH without new cash, along the power curve. |
| Core | Unchanged: crash stops 5 each at 1,253 / 1,193 / 1,107 / 1,031; 5 ETH never stopped. |
| Flex | Reduce-only sells 1.25 at 1,502 and 1.25 at 1,520; rebuy rules as above. |
| Sweep layer | The 2 ETH from 1,404 / 1,397: stop 1,343; sell into 1,418–1,423 while BTC is below 45,030. New bids only with a take-profit at the swept level, sized so a filled-then-stopped bid keeps the buffer ≥ ~18% (about 1 ETH now), and none until the breakdown is reversed. |
| Breakdown status | Confirmed on 15 December. Reversed by a 4h close with BTC above 45,030 and ETH above 1,385–1,395. |
| Events | US data 15–16 Dec, ECB and BoE 17 Dec, Bank of Japan 18 Dec: no new bids before Friday. |
| Margin rules | Liquidation ≥20% always, ≥25% offline and at weekends. |
