# The crash

4–5 December 2026: from 40 ETH to 20, by planned sells, two stops and two margin deposits (Case 1).

| When | Action | Price | ETH left | Liquidation after |
|---|---|---|---|---|
| 4 Dec | Sell 2.5 | 1,540 | 37.5 | 1,313.29 |
| 4 Dec | Limit sell 2.5 | 1,560 | 35 | ~1,293 (est.) |
| 4 Dec | Limit sell 2.5 | 1,560 | 32.5 | ~1,270 (est.) |
| 4 Dec | Reduce-only limit 2.5 | 1,585 | 30 | ~1,241 |
| 5 Dec ~06:00 | Stop market 2.5 (below 1,512) | ~1,512 | 27.5 | 1,214.69 |
| 5 Dec ~10:20 | Deposit 3,000 USDC margin | ETH ~1,391 | 27.5 | 1,103.4 |
| 5 Dec ~20:35 | Deposit 1,000 USDC margin | ETH ~1,328 | 27.5 | 1,066 |
| 5 Dec ~20:55 | Disaster stop 7.5 (below 1,285) | ~1,285 | 20 | 976.28 |
| 5 Dec ~21:15 / 23:20 | Stop ladder (reduce-only stop market): 5 ETH below 1,220, 5 below ~1,085, 5 below ~960; 5 ETH unstopped core | Not filled | 20 | 976.28 (→ ~887 → ~777 → ~575 as layers fill) |

## Market log through the crash

5–6 December. Condensed: only moves that changed a decision or taught a pattern are kept; minor updates are rolled into the row around them. The patterns themselves are catalogued in Case 2.

| Time | Move | Structure reading |
|---|---|---|
| 5 Dec 00:44 | ETH 1,551; BTC 50,608 below its 50,819 gate | Buy setup cancelled: BTC gate failed |
| 06:31–07:11 | Daily breakdown (stop 1,512 fired), cascade to 1,378, sweeps to 1,350 then 1,322; BTC 41,689 | Liquidation cascade into the cycle-low zone; first reclaim failed |
| 07:26–10:22 | Bounce to 1,420, daily close ~1,414 (−12%), descending triangle with a higher low; 3,000 USDC deposited | Higher low above 1,322 held; liquidation back ≥20% away |
| 12:30–18:12 | Five tests of ~1,411–1,419 under rising lows; BTC 45,400 rejected; ETH floor break to 1,378 then snap back to ~1,411 | Ascending triangle, then both range edges swept. Buyback cancelled by the close rule; funding is positioning, not timing |
| 18:30–20:16 | Violent hour (ETH 1,364 → 1,424); then lower highs, ETH new lows 1,360 → 1,350; BTC breaks 43k on its third test | Repeated tests weaken a level (Case 2, §2.0). ETH back in the 1,310–1,360 sweep zone |
| 20:16–20:44 | ETH to 1,327 then 1,312 (below the morning low); BTC ≈ 41,689 double bottom; first green candles | Third test of the cycle-low zone; decision deferred to the 21:00 close |
| 20:44–21:23 | Bounce fails: ETH breaks the cycle low to 1,264, 21:00 close below 1,310, climax low 1,242.66; BTC 40,797. Disaster stop 7.5 ETH filled (liq 976) | Breakdown accepted (Case 2, §2.6), no buyback. Broken support 1,310–1,322 becomes resistance |
| 21:23–22:22 | Grind up with higher lows to ~1,323 (poke), BTC back above 43k | Bounce reaches broken support. A poke is not acceptance: verdict on the close |
| 22:22–23:54 | Rejection at ~1,335 (MA50), 23:00 close below 1,310, dip to ~1,288; weekly −22%; funding turns negative. User holds 20 ETH, stop ladder 1,220 / 1,085 / 960 | Role flip held: trim branch triggered; user chose written triggers + stop ladder instead |
| 6 Dec 00:00–06:14 | Overnight: no stops hit; higher low ~1,298, grind back to ~1,343 | Broken support reclaimed and held: trim plan cancelled. Climax → rally → secondary test (stabilisation) |
| 06:14–10:12 | Two taps of ~1,350, daily close ~1,330 above 1,322; then push to ~1,359 with rising volume, SOL leading | First daily close back above broken support; volume confirms the up-move |
| 10:12–20:16 | Breakout through 1,365–1,375 to ~1,410; higher lows ~1,385–1,395 under a flat top at 1,420–1,424 (rejected twice): an ascending-triangle compression. BTC 45,111 (high 45,370, just under the 45,400 gate); SOL ~60.2 at its high. Funding positive on all three (ETH +0.0085%/8h) | Bounce high flipped to support; higher high in. ETH under 1,400–1,425 (last lower high). Leverage ~3.1×: hold, no adds; trim only on a rejection with a 1h close below ~1,365 |
| 20:16–20:39 | Breakout: ETH through the 1,420–1,424 flat top to ~1,444; BTC clears the 45,400 gate to ~46,670; SOL new high ~61.6. Funding modest (ETH +0.002–0.009%/8h) | Ascending triangle resolves up with BTC leading. Mid-candle: confirmation needs the 21:00 close above ~1,425 and a held retest. Leverage ~3.0×: core unchanged; optional 1 ETH probe best on the retest (~1,425–1,435, stop ~1,405) |
| 20:39–21:05 | 21:00 close ~1,433 above 1,425; retest wick to ~1,423–1,425 bought back to ~1,437 (high 1,453.9). BTC dips to ~46,150 and bounces to ~46,725; SOL ~61.9. Funding ~+0.001%/8h | Breakout confirmed and the first retest held: the trend-shift signal on the 1h. Core: T1 raised to a 1h close below ~1,385; no adds (≈3.0×). The optional 1 ETH probe qualifies at market (~1,437, stop ~1,410, targets 1,500 / 1,540) |

## The first plan after the crash (superseded)

Written on the morning of 6 December, a day after the crash low.

| Horizon | Plan |
|---|---|
| Position | 20 ETH perp (no ETH spot) plus 800 SOL spot (separate account, confirmed), ETH liquidation ~976 (~3.5× effective leverage on the ETH account), stop ladder 5 ETH each below 1,220 / ~1,085 / ~960 (reduce-only), 5 ETH core, zero cash. Regime: downtrend, stabilising (climax 1,243, higher low ~1,298). |
| Short term (1–3 days) | Resistance 1,345–1,365 (bounce high), then 1,400–1,425 (last lower high); support ~1,298, 1,243, then the ladder. Rejection at 1,345–1,365 with a 1h close back below ~1,322: trim 5 ETH (liquidation ~850) and cancel the 960 stop. 1h acceptance above ~1,365: hold. Event risk: Fed decision ~03:00 SGT on 10 Dec. |
| Optional range idea (only if it fits) | If the 1,425 breakout fails (rejection, 1h close back below ~1,410, BTC under ~45,400): sell 5 ETH reduce-only at ~1,415–1,420, stop-buy back at ~1,435, limit buy back at ~1,375 (~3R). Cancel the 960 stop while it is open. If price then closes below ~1,365, the sale counts as the T1 trim. No obligation to trade it. |
| Trade ideas: flexible entry, fixed risk | Agreed 6 Dec: entries can be flexible (a clean break without a retest, a strong retest, a clear rejection wick), and the BTC gate is a preference for small sizes. Non-negotiables: a stop placed with the entry, size within the risk budget and the liquidation cap (~1–1.5 ETH for buy-first), reward ≥ ~1.5–2× risk, no averaging down, and the core plan untouched. Execution: one trigger (the key hourly close), other signals only adjust size; enter at market if R:R still passes, split limits across the zone, or use a buy-stop above the retest's high to catch the bounce without watching. |
| Optional 1 ETH probe (only if it fits) | A tactical trade, not a core add: only after confirmation (1h close above ~1,425, held retest, BTC above ~45,400). Buy 1 ETH near 1,425–1,435; reduce-only stop below ~1,398; targets ~1,500 then ~1,540 (≈2.3–3.5R). Liquidation ~976 → ~999, so every ladder layer stays ≥20% above it. Closed at the stop or target; never averaged down; skipped if unconfirmed. |
| Long-term roadmap (goal, recomputed at each step) | Stay in with moderate risk and don't miss the uptrend. Agreed path (6 Dec): below 2,500, add only after a confirmed trend (acceptance above the last lower high plus a held retest, BTC confirming), pyramiding back to a 2.5× ceiling (reached near ~1,595 with 20 ETH): ~27 ETH at 2,000, ~32.6 ETH by ~2,300. From 2,500 no adds (ceilings 1.5×, then 1.25× above 3,500); price lowers leverage. At ~4,000 (projected ~32.6 ETH, ~85k equity, 1.53×), top up to 40 ETH on the perp if leverage after the top-up is ≤ ~2.0× (projected 1.88×, liquidation ~1,905, ~52% away), the trend is confirmed and 7-day funding is ≤ +0.01%/8h. Backup if any condition fails: fill the gap with spot (new cash, or a SOL rebalance if the band calls for it). Size cap 40 ETH. Raise the stop ladder under each new higher low. |
| Avoid | Adding before confirmation or above 2.5×, higher-beta swaps (ETH → SOL), selling at lows, decisions mid-candle or in thin weekend hours. |
