# Long-term thesis card

```
My core beliefs in DeFi are transparency, immutability, trust and fairness. It is like a democratic society: we elect people to manage it; if they do well we keep them, if not we move to the next one. If ETH keeps its standard, continues to earn trust and stays fair, I keep it. New contenders offering speed, like Solana, I also keep for a portion. Don't listen to claims; look at actual data and applications. A new chain stays on the watch list until it demonstrates value. A long-term investment setup, not a VC.
```

|  |  |
|---|---|
| Thesis | Chains are 'elected' to roles by how well they deliver transparency, immutability, trust and fairness, proven by data and real applications. Ethereum holds the trust-and-settlement role; Solana holds a smaller speed-and-consumer-apps role. Hold each while it keeps earning its role. |
| Principles | Data and applications over claims. New chains: watch list only, until they show sustained usage. Long-term allocation, not early-stage speculation. |
| Wrong if | Formula-based, see 'Thesis signals' below: seven signals per chain, computed monthly from real data, with parameters recalibrated quarterly. Price alone is never a thesis exit. |
| Allocation | First election (6 Dec 2026): 50 / 50 ETH and SOL by exposure (notional), rebalance band 33–67% to keep rebalancing rare. Holdings: ETH 20 perp (no ETH spot; originally 40), SOL 800 spot (unchanged). On 6 Dec (ETH ~1,395, SOL ~58.6): ETH ~27.9k (37%), SOL ~46.9k (63%); whole-portfolio leverage ~1.34×. SOL reaches 67% if it outperforms ETH by ~21%. |
| Review cadence | Agreed rule: a fixed quarterly 'election' (chain matrix scores) plus the monthly signal check. Headlines go to the position layer; the thesis is judged only at review time. |
| Action ladder | One signal: note it. Two: reduce leverage. Three or one decisive event: reduce the holding in steps, into strength. Losing an election never means selling everything at once. Re-elect only when the signals reverse. |
| Defence priority | 1) Stop ladder (automatic). 2) Plan trims on structure breaks. 3) Last, and only with at least two supporting signals: sell part of the SOL spot to add margin to the ETH account. |
| Survival rules | Because the position is leveraged: liquidation ≥20% away and below major sweep zones; stop ladder under the cycle low; nothing added before scheduled events. |
| Vehicle | Spot is the purest long-term hold (no liquidation, no funding). Move the core toward spot over time; perp only within the leverage ceiling (Chapters 14 and 18). |
| Size | Must survive a −70% to −80% drawdown, which every crypto cycle has produced. |

## Thesis signals: formulas with tunable parameters

Each signal is computed monthly per chain from public data. Parameters (θ, windows) start at the defaults below and are recalibrated quarterly from the metric's own history: θ = max(default, k·σ), where σ is the standard deviation of that metric's change over the trailing 3 years and k = 2. Every change is dated in the journal.

| # | Signal (value) | Formula | Fires when (default) |
|---|---|---|---|
| S1 | Usage share (data over claims) | S = chain's 90-day avg of [fees USD, active addresses, app revenue] ÷ peer-basket total (top smart-contract chains incl. L2s for ETH); average the three shares | S down > θ_U = 30% vs 6 months ago, at two consecutive monthly checks |
| S2 | Capital (trust) | F = net spot-ETF flows over trailing 90 days ÷ ETF AUM | F < −θ_F = −15% |
| S3 | Relative strength | R = chain / BTC price ratio, monthly close | R below its 3-year low for 2 monthly closes |
| S4 | Decentralisation (trust) | N = Nakamoto coefficient (fewest entities controlling ⅓ of stake); M = largest single entity's stake share | M > 33%, or N down > 30% vs its 12-month average |
| S5 | Liveness and immutability | H = hours of halted block production in trailing 90 days; any finalized-tx rollback | Rollback: decisive. H > θ_H = 4 h, or ≥ 2 halts |
| S6 | Fairness | C = share of blocks excluding sanctioned-address transactions (90-day avg), where measurable | C > θ_C = 70% sustained over the quarter |
| S7 | Security | Event: a demonstrated attack class on the chain or its cryptography | No published, scheduled fix within 6 months: decisive |

| Score (signals fired; decisive = 3) | Action (action ladder) |
|---|---|
| 0 | Hold; keep the election result |
| 1 | Note it; watch at the next monthly check |
| 2 | Reduce leverage on that chain (toward 1.3–1.5×) |
| ≥ 3 | Reduce the holding in steps, into strength; re-elect only when the score falls back to 0–1 |

> **Anti-rationalisation rule.** Recalibrate parameters only at the quarterly review, from the formula, and never loosen a threshold while its signal is firing. Tuning is for accuracy, not for keeping a position.

## Chain matrix ("election scorecard")

Score each chain 1–5 per column at the quarterly review, from data, not announcements. Roles are slots; a chain keeps its slot while its scores hold, and a watch-list chain is promoted only after sustained proof.

| Criterion | What to check (data) | ETH | SOL | Watch list |
|---|---|---|---|---|
| Transparency | Open code, public governance, verifiable state |  |  |  |
| Immutability | No rollbacks; uptime and finality record |  |  |  |
| Trust / decentralisation | Stake and client concentration, security incidents |  |  |  |
| Fairness | Censorship resistance, MEV impact, equal access, fees |  |  |  |
| Performance | Throughput, latency, cost per transaction |  |  |  |
| Real usage | Fees, active users, app revenue, developer activity |  |  |  |
| Role | Slot it holds in the portfolio | Trust and settlement (core) | Speed and consumer apps (portion) | None until proven |
