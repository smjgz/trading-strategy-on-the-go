# Case 3 · Three-year review: how the drawdown happened

The core was built by quarterly DCA from March 2024 to August 2025, with no reductions: 40 ETH perp at an average entry of ~3,000 and 800 SOL spot at ~180 (the quarter-by-quarter record is in Appendix C). It was then held, untouched, from the August 2025 high through the decline. Figures as of 6 Dec 2026 (ETH ~1,395, SOL ~58.6); funding paid over the period is not included, so the true capital figure is higher.

| Item | ETH (perp) | SOL (spot) | Total |
|---|---|---|---|
| Realised loss | ~31.0k (12.5 sold ~1,551; 7.5 stopped ~1,285) | 0 | ~31.0k |
| Unrealised loss | ~32.1k (20 ETH vs 3,000) | ~97.1k (−67%) | ~129.2k |
| Value now | ~8.8k equity | ~46.9k | ~55.6k |
| Capital in (implied, ex-funding) |  |  | ≥ ~216k |
| Drawdown |  |  | ≈ −74% |

## Context

- The market itself fell hard: ETH −72% and SOL −81% from their highs, BTC −65%. A plain 50/50 spot holder at the same entries would be down ~60%.
- Versus spot, the perp costs ~14 points, but holding a perp was a deliberate choice, so that is not a fair benchmark for 'mistakes'. The fair benchmark is the same 40 ETH perp run with a deleveraging rule (table below).
- Break-even needs the whole portfolio ×~3.1 from here (e.g. ETH ~4,380 with SOL ~184), because 20 ETH were sold.

## Fair benchmark: the same perp with a deleveraging rule

Start: 40 ETH perp, debt ~52.1k (leverage ~1.36× at the 4,946 high). Path: the decline to 1,395, simplified as one leg (real bounces add some whipsaw cost). Funding is ignored on both sides. Actual equity excludes the 4,000 USDC deposited during the crash.

| Path | ETH left | Equity at 1,395 | Avg sale price | Liquidation |
|---|---|---|---|---|
| Hold with no action | 40 | 0 (liquidated: liq ~1,329 > low 1,243) | — | — |
| Actual (late trims + stop) | 20 | ~4.8k (+4k deposits) | ~1,451 | ~976 |
| Cap 2.5× (rebalance every −10%) | ~22.4 | ~10.4k | ~1,780 | ~950 |
| Cap 2.0× | ~22.4 | ~13.9k | ~1,970 | ~790 |
| Cap 1.5× (band rule) | ~24.2 | ~21.3k | ~2,510 | ~530 |

So the **pure mistake**, measured against a disciplined version of the same choice, is roughly **~6k USDC** against a 2.5× rule, ~9k against 2.0×, ~17k against the 1.5× band, plus the 4,000 USDC of emergency deposits a rule would not have needed. The rest of the loss is the market plus the chosen perp exposure. And without the active management on 4–5 Dec, the position would have been liquidated.

## Statistical view: same capital, same start, unknown end

Equal capital (93.3k) at ETH 3,500: spot buys 26.7 ETH; a 1.5× perp holds 40 ETH (debt 46.7k, liquidation ~1,190); a 2.5× perp holds 66.7 ETH. Left: equity at each end price along a straight path. Right: 3,000 random one-year paths (volatility 75%, no drift, funding 8%/yr on the perps).

| End price | 1,000 | 2,000 | 3,000 | 4,000 | 5,000 | 6,000 |
|---|---|---|---|---|---|---|
| Spot 1× (26.7 ETH) | 27k | 53k | 80k | 107k | 133k | 160k |
| Perp 1.5× static (40 ETH) | 0 | 33k | 73k | 113k | 153k | 193k |
| Perp 1.5× + sell rule | 11k | 37k | 73k | 113k | 153k | 193k |
| Perp 2.5× static | 0 | 0 | 60k | 127k | 193k | 260k |

![Figure C3.1. Left: leverage steepens the line both ways around the start. Right: across random paths the average is similar, but the typical (median) outcome falls with leverage and the chance of losing more than half rises from 29% (spot) to 50% (1.5×) and 70% (2.5×).](../images/stats_spot_vs_perp.png)

*Figure C3.1. Left: leverage steepens the line both ways around the start. Right: across random paths the average is similar, but the typical (median) outcome falls with leverage and the chance of losing more than half rises from 29% (spot) to 50% (1.5×) and 70% (2.5×).*

| 1-year Monte Carlo (start 93k) | Mean | Median | Lose > 50% | Liquidated |
|---|---|---|---|---|
| Spot 1× | ~93k | ~71k | 29% | 0% |
| Perp 1.5× static | ~83k | ~47k | 50% | 29% |
| Perp 1.5× + sell rule | ~83k | ~47k | 50% | 0% |
| Perp 2.5× static | ~80k | 0 | 70% | 67% |

- **Average:** roughly equal without funding; funding makes every perp worse than spot on average unless the trend is strongly up. With a 30%/yr uptrend the 1.5× perp only matches spot on average (~129k vs ~126k).
- **Typical outcome:** leverage lowers the median (volatility drag). Half the time, the 1.5× perp ends below ~47k.
- **Tails:** leverage buys a better best case (+33k at 6,000) with a worse worst case (−27k at 1,000).
- **The rule's job** is not return, it is survival: it removes liquidation (29% → 0%) and leaves 11k instead of 0 at 1,000. That is the cost-benefit of the 'mistake' in one line.

## The mistakes, ranked by cost

1. **Perp used as a spot substitute, with no leverage rule.** Leverage was under 1.3× near 5,000 but rose to ~3.5× as price fell, which forced 20 ETH to be sold near the lows (~31k realised). Spot would have forced nothing.
1. **No profit-taking or trim-into-strength plan.** At the highs the book showed ~78k unrealised on ETH and ~91k on SOL; none was banked or used to cut leverage. A band rule would have trimmed at far higher prices.
1. **DCA on a leveraged position.** Averaging works on spot; on a perp each add also adds debt and lifts the liquidation price, so DCA into a decline raises risk exactly when it is highest.
1. **No cash reserve.** Zero cash meant the only defences in the crash were selling ETH or depositing late.
1. **Funding drag (unmeasured).** On ~100–150k of notional, ordinary funding can cost several thousand USDC a year. Check the account's funding history to put a number on it.

## What went right

- No liquidation: the position survived a −72% ETH drawdown, so recovery is still possible.
- SOL was held as spot: down hard, but it cannot be forced out.
- From 5 Dec the rules exist: leverage loop, stop ladder, thesis signals, allocation band.

> **The one-line lesson.** The assets caused most of the loss; the structure turned a deep drawdown into a permanent one by forcing sales at the lows. Survive first, then size for a −80% cycle, then hold.
