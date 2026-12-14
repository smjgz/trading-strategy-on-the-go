# Chapter 21 · Small samples: why 20 trades prove very little

The playbook reviews a setup after 20–30 trades. That is a sensible checkpoint, but it is not proof. Trading results are noisy, and a short run can make a good setup look broken or a bad one look brilliant.

## 21.1 The numbers

Take a setup that is genuinely profitable: it wins 40% of the time, winners pay 2R and losers cost 1R, so the expectancy is +0.2R per trade. A simulation of 200,000 runs shows how often it still looks like a loser:

| Trades taken | Chance the total is still negative | Win rate you might observe (90% of runs) |
|---|---|---|
| 20 | 25% | 20–60% |
| 50 | 16% | 28–52% |
| 100 | 9% | 32–48% |
| 200 | 2% | 34–46% |

Losing streaks are normal too. Over 100 trades of the same good setup, the longest losing streak is typically about 7: there is an 87% chance of at least 6 losses in a row, a 49% chance of 8, and a 21% chance of 10.

## 21.2 What to do with that

- **Judge process first.** In a small sample, 'did I follow the card?' tells you more than the P&L does.
- **Size for the streak.** At 1R = 20 USDC, ten losses in a row is 200 USDC. If that would change your behaviour, the size is too big.
- **Retire a setup on evidence, not on a bad week.** Twenty trades can flag a problem worth looking at; 100 or more are needed to be fairly sure.
- **The same humility applies to good runs.** Five wins in a row is not a new edge.
- **Small trades are mostly noise.** At small size, short-term results sit close to zero for a long time; for a long-term holder, how the main position is held through the cycle matters far more (Case 4 is one example).

> **In one line.** Expect long losing streaks even from a good setup, size so you can sit through them, and judge the process before the result.
