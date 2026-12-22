# Chapter 9 · BTC as the gate: cross-asset confirmation

ETH and SOL rarely hold a move that BTC refuses to join. BTC carries most of the market's liquidity, ETF flows and macro attention, so when it turns, everything follows; alts mostly decide *how far*. Treat BTC as a gate: a signal on ETH is only fully valid when BTC is not fighting it.

## 9.1 The four combinations

| ETH signal | BTC | Read | What to do |
|---|---|---|---|
| Bullish (breakout, reclaim) | Confirms (breaks its own level) | Broad move: highest quality | Act on the plan |
| Bullish | Fails or fades | Alt move without the leader: often reverses | Wait, or demand extra confirmation |
| Bearish (break, rejection) | Holds its levels | Isolated weakness: may be a sweep | Act, but expect possible reclaim |
| Bearish | Breaks too | Broad sell-off: the strongest bearish signal | Act on the plan; protect first |

## 9.2 Beta and leadership

- **Beta:** alts move more than BTC in both directions. In the 5 Dec week BTC fell ~29%, ETH ~22%, SOL ~23% (ETH held up better that week, which is unusual); in bounces SOL typically leads. Higher beta is welcome in an uptrend and dangerous in a downtrend.
- **Leadership:** who moves first matters. SOL leading a bounce shows risk appetite returning; BTC leading shows real money (ETFs, macro) returning. The best rallies have both.
- **Relative strength:** ETH/BTC rising means ETH is outperforming. Compare % changes over the same window rather than eyeballing two charts with different scales.

## 9.3 Three gate events from the crash

| Time | ETH | BTC | Outcome |
|---|---|---|---|
| 5 Dec 00:44 | Buy setup ready at 1,551 | Below its 50,819 gate | Setup cancelled; the crash followed |
| 5 Dec 22:22 | Poke above 1,322 | Wick to ~43,700, faded | ETH rejected at the 23:00 close |
| 6 Dec 10:12 → 11:31 | Stuck at 1,345–1,365 | Flat under 44k, then broke above it | ETH broke out to ~1,410 only once BTC joined |

## 9.4 Rules

1. Before any add or breakout entry on ETH, check BTC's nearest level: is BTC above it, or rejecting it?
1. A breakout on ETH with BTC failing at its own level counts as unconfirmed: wait one more close.
1. Trims and protective stops do **not** wait for BTC: risk-reducing actions need less proof.
1. When BTC and ETH disagree for hours, size down or do nothing; the disagreement usually resolves in BTC's direction.
1. On event days (Fed, CPI, ETF news), read BTC first: it reacts first and sets the tone.

## 9.5 Measuring beta

![Figure 9.1. Rolling 60-day beta of ETH and SOL daily returns to BTC since 2021. Beta above 1 means the coin moved more than BTC on average; it rose to around 1.9 for ETH and 2.1 for SOL in late 2025, and fell back to about 0.9 for both in December 2026.](../images/ch12_beta.png)

*Figure 9.1. Rolling 60-day beta of ETH and SOL daily returns to BTC since 2021. Beta above 1 means the coin moved more than BTC on average; it rose to around 1.9 for ETH and 2.1 for SOL in late 2025, and fell back to about 0.9 for both in December 2026.*

Beta answers a simple question: when BTC moves 1%, how far does this coin move on average? Over the whole period since 2021, ETH's beta to BTC was about 1.1 and SOL's about 1.2. It is not constant. In the late-2025 sell-off both alts fell nearly twice as far as BTC; in December 2026 both moved slightly less than BTC, which is unusual and tends not to last.

| Use | How |
|---|---|
| Sizing | Divide the risk budget by beta: a coin with beta 2 needs half the size for the same BTC-driven risk |
| Hedging | To hedge 10 ETH with BTC at beta 1.1, short about 1.1 × the ETH value in BTC |
| Expectations | If BTC is likely to drop 5% to its level, a beta-1.5 coin is likely to drop about 7–8% |

## 9.6 Relative strength in practice

- **Use the ratio chart.** ETH/BTC and SOL/BTC show outperformance directly. A ratio making higher lows while both prices fall says the alt is being accumulated against BTC.
- **Compare reactions over the same window.** In the seven days to 21 December 2026 BTC fell about 3% while ETH and SOL rose 3–4%: the alts were leading, without the leader's confirmation.
- **Leadership rotates.** Early in a recovery BTC usually leads; later the alts take over and beta rises. A late rise in alt beta with BTC stalling is often a sign of a mature move.

## 9.7 The gate in numbers

The gate rule turns into three checks before an ETH entry. Each takes a minute.

| Check | Pass | Fail |
|---|---|---|
| BTC against its own key level | Above it, or reclaiming it on a close | Below it, or rejected from it |
| BTC on the same timeframe | Same direction as the ETH setup | Opposite direction |
| Timing | BTC moved first or with ETH | ETH moved alone for several hours |

Three passes: act on the plan. One fail: halve the size or wait one more close. Two or more: do not enter a new position, but risk-reducing actions still go ahead.

## 9.8 When the gate does not apply

- **Coin-specific news:** an upgrade, a hack or a listing moves one coin regardless of BTC.
- **Ratio trades:** a long ETH / short BTC position is designed to ignore BTC's direction.
- **Stablecoin-quoted stock perps and commodities** follow their own markets (Chapter 33).
- **Low correlation regimes:** when the rolling correlation to BTC falls well below its usual 0.8–0.9 (Chapter 28), the gate tells you less; Section 9.13 turns this into a dial.

## 9.9 The gate is a dial, not a switch

The gate rules above treat BTC as on or off: confirming or fighting. In reality the link between BTC and the other coins has a strength, and the strength changes. The simplest way to measure it is correlation squared, written R². It is roughly the share of a coin's daily moves that BTC's moves explain; the rest is the coin's own movement, driven by its own news, flows and narratives.

| Correlation with BTC | BTC explains (R²) | The coin's own share | What it feels like |
|---|---|---|---|
| 0.95 | about 90% | about 10% | A leveraged copy of BTC |
| 0.90 | about 81% | about 19% | BTC decides; the coin adds a little |
| 0.80 | about 64% | about 36% | BTC leads, but the coin often has its own day |
| 0.70 | about 49% | about 51% | Half and half: the coin's own chart matters as much as BTC's |
| 0.50 | about 25% | about 75% | Mostly its own market; BTC is background |

The table shows why a small fall in correlation is a big change. Going from 0.9 to 0.7 still sounds 'highly correlated', but the coin's own share of its movement goes from about a fifth to about a half.

![Figure 9.2. The share of ETH's and SOL's daily moves explained by BTC, over rolling 90-day windows. For ETH it has ranged from 43% to 92% and was about 77% in December 2026. SOL was almost independent of BTC in mid-2021 and has moved much closer to it since.](../images/ch9_dial.png)

*Figure 9.2. The share of ETH's and SOL's daily moves explained by BTC, over rolling 90-day windows. For ETH it has ranged from 43% to 92% and was about 77% in December 2026. SOL was almost independent of BTC in mid-2021 and has moved much closer to it since.*

Three things stand out. The share is never fixed: ETH's has ranged between about 45% and 90%, sometimes moving 30 points in a few months. It rises in sell-offs, when everything is sold together, and falls in calmer periods and in rallies driven by a coin's own story. And SOL shows what real independence looks like: in mid-2021, during its own ecosystem boom, BTC explained almost none of its daily moves.

## 9.10 Correlation and beta measure different things

Correlation says how reliably two coins move in the same direction. Beta (Section 9.5) says how far the coin moves for each 1% of BTC. They can change separately, and the difference matters for trading.

![Figure 9.3. Each dot is one day: BTC's return across, ETH's up. In 2021 the cloud was wide: same average slope, but many days where ETH did its own thing. In 2026 the dots sit tightly on the line: BTC explained 80% of ETH's daily moves.](../images/ch9_scatter.png)

*Figure 9.3. Each dot is one day: BTC's return across, ETH's up. In 2021 the cloud was wide: same average slope, but many days where ETH did its own thing. In 2026 the dots sit tightly on the line: BTC explained 80% of ETH's daily moves.*

| Year | Correlation | BTC explains | Beta | Beta on BTC up days | Beta on BTC down days |
|---|---|---|---|---|---|
| 2021 | 0.77 | 59% | 1.02 | 0.68 | 1.29 |
| 2022 | 0.89 | 80% | 1.22 | 1.10 | 1.17 |
| 2023 | 0.83 | 68% | 0.88 | 0.71 | 1.00 |
| 2024 | 0.79 | 63% | 0.97 | 0.92 | 1.06 |
| 2025 | 0.82 | 67% | 1.47 | 1.43 | 1.61 |
| 2026 | 0.90 | 80% | 1.14 | 1.23 | 0.98 |

![Figure 9.4. ETH's beta to BTC measured separately on BTC's up days and down days. In every year from 2021 to 2025 ETH fell harder with BTC than it rose with it. 2026 is the first year in the data where the down-day beta was lower.](../images/ch9_updown.png)

*Figure 9.4. ETH's beta to BTC measured separately on BTC's up days and down days. In every year from 2021 to 2025 ETH fell harder with BTC than it rose with it. 2026 is the first year in the data where the down-day beta was lower.*

The split between up days and down days is where decoupling would show first, and 2026 is interesting. In every earlier year ETH amplified BTC's falls more than its rises, which is the usual pattern for a higher-risk asset. In 2026 the pattern flipped: on ordinary days ETH followed BTC's rises by 1.23 and its falls by only 0.98. On the really bad days, though, the old pattern held. On the 30 days in 2026 when BTC fell more than 3%, ETH fell 5.6% on average against BTC's 5.2%, and fell less than BTC on only 27% of them. The fair reading: ETH has started to hold up better on normal down days, but in a sharp sell-off it is still sold with BTC and a little harder.

## 9.11 Each coin's own track

A useful way to see a coin's own story is to strip out the part of its return that BTC explains. Each day, take the coin's return and subtract beta × BTC's return, using the beta of the previous 90 days. What is left is the coin's own component. Chained over time, it shows when the coin was rising or falling for reasons of its own.

![Figure 9.5. ETH's and SOL's own components since April 2021, after removing the BTC-driven part of each day's return. The long swings line up with each coin's own narratives.](../images/ch9_own.png)

*Figure 9.5. ETH's and SOL's own components since April 2021, after removing the BTC-driven part of each day's return. The long swings line up with each coin's own narratives.*

| Period | ETH's own track | SOL's own track | The narrative behind it |
|---|---|---|---|
| 2021 | Up about 2× | Up about 7× | DeFi and NFTs on Ethereum; SOL's ecosystem boom as a fast, cheap chain |
| 2022 | Held up, peak before the Merge | Fell by about 70% | ETH's move to proof of stake; SOL's link to FTX and its collapse |
| 2023 to April 2025 | Fell back below its 2021 start | Recovered strongly in late 2023 | Value leaking to ETH's layer-2 networks; SOL's revival in trading and memecoins |
| Mid-2025 to now | Rose by about 2× from the low | Roughly flat | ETH treasury companies, staking and stablecoin growth; SOL steady |

Two lessons follow. Coins do have their own tracks, and they are large: SOL's own component rose sevenfold in 2021 and ETH's halved from 2022 to 2025, whatever BTC did. But the tracks move in multi-month swings tied to narratives, not day to day. On a single day BTC still dominates; over a year a coin's own story can dominate.

## 9.12 Narratives and the long-run case for decoupling

As the networks mature, each large coin is developing a story that is less about crypto as a whole and more about what the network does. That is the long-run case for the link to BTC to weaken:

| Coin | Its own narrative | What would drive it apart from BTC | What keeps it tied |
|---|---|---|---|
| BTC | Digital store of value, macro hedge | ETF and treasury-company flows, macro liquidity | — |
| ETH | Settlement layer for stablecoins, tokenised assets and DeFi; yield from staking and fees | Usage and fee growth, staking products, institutional tokenisation | Shared investors, leverage and liquidity; ETH treasury companies copying the BTC model |
| SOL | Fast, cheap chain for payments, trading and consumer apps | Activity and revenue on the network, its own ETF and treasury flows | Higher beta: sold first in risk-off moves |

The case against fast decoupling is also strong. The same traders hold all three, often with leverage, and sell all three when they need cash. Correlations jump towards 1 in every crash. And the history so far is mixed: in the data since 2021, the periods when ETH and SOL moved apart from BTC were as often to the downside as the upside. Decoupling is likely to be gradual, uneven, and most visible in calm markets and narrative-driven rallies, and least visible in sell-offs.

## 9.13 Using the gate as a dial

Rather than switching the gate on or off, scale how much weight BTC gets with the current 90-day correlation:

| 90-day correlation | Weight on BTC's level | In practice |
|---|---|---|
| Above 0.85 | BTC decides | Use the gate rules of Section 9.4 as written; ETH's own signals need BTC's confirmation |
| 0.70 to 0.85 | BTC is a strong input | An ETH signal against BTC is allowed at reduced size; a daily close on ETH's own level counts as much as BTC's |
| 0.50 to 0.70 | BTC is one input of several | Trade ETH mostly on its own chart; use BTC for risk checks, not entries |
| Below 0.50 for months | BTC is background | The coin is in its own regime; still check BTC before adding leverage |

Two rules keep the dial safe. First, the dial only loosens entries: risk-reducing actions and the leverage rules never wait for BTC or ignore it. Second, read the dial on the downside separately. A coin that has started to fall less than BTC on ordinary days, as ETH did in 2026, can still be sold with BTC in a crash, so the crash scenarios of Chapter 26 keep using a correlation close to 1.

A worked example from December 2026. The 90-day correlation was 0.88, so BTC still decided by the table. On 21 December ETH closed above its own level while BTC closed below 45,500. Under the dial that is a split verdict: ETH's close allowed a small position to stay, but not new buying until BTC reclaimed its level.

Measuring the dial takes a few cells in a spreadsheet of daily closes: daily returns in two columns, CORREL over the last 90 rows for the correlation, its square for R², and SLOPE of the coin against BTC for beta. Splitting SLOPE into BTC's up days and down days gives the asymmetry of Figure 9.4. Check it once a month.

## 9.14 Signs that a coin is really going its own way

1. **Correlation stays lower for months,** not weeks: below about 0.7 for at least a quarter.
1. **Down-day beta stays below up-day beta** for more than one year, and the gap holds on BTC's worst days too.
1. **The ratio chart turns up:** ETH/BTC or SOL/BTC makes higher highs and higher lows on the weekly chart.
1. **The coin holds its levels when BTC breaks its own,** repeatedly, and the daily closes confirm it.
1. **Coin-specific news moves price while BTC is flat:** staking or ETF flows, fee revenue, stablecoin growth.

None of these is enough alone. Two or three together, lasting a quarter or more, would justify moving the dial one step. Until then, the coin's own narrative is a reason to hold it, and BTC is still the reason to time it.

> **Exercise.** For the next three setups you see, write BTC's nearest level and its state (confirming, fading, neutral) in the journal's notes before acting. After ten setups, compare outcomes: confirmed vs unconfirmed.
