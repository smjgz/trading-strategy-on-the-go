# Chapter 18 · Execution algorithms: TWAP, VWAP and splitting large orders

A plan says what to buy and why. Execution decides what it costs. For a small order the difference is a fee and a few cents of spread. For an order that is large next to the book, the way it is sent can cost more than the trading idea earns. This chapter explains why large orders move prices, how time-based and volume-based algorithms spread them out, and how to choose and grade an execution method. Chapter 34 builds on it with strategies that are run by rules from start to finish.

## 18.1 Why a large order moves the price

An order that takes liquidity uses up the resting orders on the other side (Chapter 16). Part of the price move it causes is temporary: the book refills after a few minutes. Part is permanent: other traders see the buying and revise their own prices. Studies across many markets have found a simple rule of thumb for the size of the move:

```
impact ≈ daily volatility × √(order size ÷ daily volume)
```

The square root is the important part. Doubling the order does not double the impact; it raises it by about 40%. But it also means even small orders have some cost, and that the cost rises quickly at first.

| Order as a share of daily volume | Impact with 4% daily volatility | Example on a market trading 500 million USD a day |
|---|---|---|
| 0.01% | about 0.04% | 50,000 USD |
| 0.1% | about 0.13% | 500,000 USD |
| 1% | about 0.4% | 5 million USD |
| 5% | about 0.9% | 25 million USD |

For a private trader on BTC or ETH the first row is usual, and impact is small. It matters on three kinds of market: small tokens, newer perps and stock perps outside main hours, and any market at weekends and in the minutes around news, when the book is a fraction of its normal depth. The rule also explains why large holders, funds and treasury companies spread their buying over days.

## 18.2 The trade-off: impact against timing risk

![Figure 18.1. Illustrative. Spreading an order over more time lowers the expected impact cost but raises the chance that price moves away before the order is done. A sensible duration sits where the two together are smallest; with these assumptions, near one and a half hours.](../images/ch32_impact.png)

*Figure 18.1. Illustrative. Spreading an order over more time lowers the expected impact cost but raises the chance that price moves away before the order is done. A sensible duration sits where the two together are smallest; with these assumptions, near one and a half hours.*

Splitting an order is a trade. A fast execution pays more impact but finishes before the market can move. A slow execution pays less impact but carries the risk that price drifts away, up for a buyer or down for a seller. The best known framework for this, from Almgren and Chriss, finds the schedule that minimises expected cost plus a penalty for the uncertainty. The practical version is simpler:

- **The more urgent the reason to trade,** the shorter the execution. An exit after a broken thesis or before a margin problem is urgent; a planned add to a core position is not.
- **The thinner the book compared with the order,** the longer the execution.
- **The more volatile the market,** the more the timing risk grows with each extra hour, which argues for shorter windows in fast markets, not longer ones.
- **If you expect price to move in your favour,** a slow buy is fine. If you expect it to move against you, the slow buy is a bet against your own view.

## 18.3 TWAP: equal pieces over a set time

A time-weighted average price order splits the total into equal pieces sent at regular intervals. Its aim is to end with an average price close to the average price of the period. It needs no forecast of volume and is easy to reason about, which is why it is the most common execution algorithm.

| Setting | Meaning | Typical use |
|---|---|---|
| Total size | The full amount to buy or sell | From the sizing rule (Chapter 23) |
| Duration | How long the order runs | Minutes for urgent trades; hours to days for core changes |
| Interval | Time between pieces | Shorter means smaller pieces |
| Randomise | Vary the interval and piece size | Harder for other algorithms to detect |
| Price limit | A maximum or minimum price for each piece | Stops the algorithm chasing a runaway market |
| Reduce-only | Can only shrink a position | Every TWAP used to exit |

On Hyperliquid, a TWAP sends its pieces at least 30 seconds apart, runs for between five minutes and seven days, caps each piece's slippage at 3%, and lets later pieces grow up to three times the normal size to catch up if earlier ones did not fill. The minimum total is 100 USD, with pieces of at least 10 USD. A 20 ETH buy over two hours at the minimum interval becomes 240 pieces of about 0.083 ETH, each around 125 USD at 1,500.

| Strength | Weakness |
|---|---|
| Simple, predictable, available on most venues | Ignores when volume is high or low: heavy in quiet hours, light in busy ones |
| Keeps each piece small against the book | Keeps buying in a trend against you: it has no view |
| Easy to grade: compare with the period's average price | A regular pattern can be spotted and traded against unless randomised |

## 18.4 VWAP as a benchmark and as a level

The volume-weighted average price of a period is the average price paid by everyone who traded in it, with each trade weighted by its size:

```
VWAP = Σ (price × volume) ÷ Σ volume
```

It is used in two ways. As a benchmark, a buyer who paid less than the period's VWAP did better than the average participant. As a level, a VWAP anchored at a turning point shows the average cost of everyone who traded since then: when price is above it, that group is in profit on average and tends to defend it; when price is below, they are in loss and tend to sell into rallies back to it.

![Figure 18.2. ETH daily closes with VWAPs anchored at the 21 September high, the 4 November lower high and the 5 December low, using daily typical price and volume. By 18 December ETH at about 1,516 was above the cost of buyers since the low (about 1,410) but below the cost of buyers since November (about 1,637) and since September (about 1,963).](../images/ch32_avwap.png)

*Figure 18.2. ETH daily closes with VWAPs anchored at the 21 September high, the 4 November lower high and the 5 December low, using daily typical price and volume. By 18 December ETH at about 1,516 was above the cost of buyers since the low (about 1,410) but below the cost of buyers since November (about 1,637) and since September (about 1,963).*

Read with the chart, the three lines tell a story. Buyers since the December low are about 7% in profit; buyers since early November are about 7% under water and likely to sell rallies toward 1,640; buyers since September need another 30%. A recovery that reclaims the November-anchored VWAP would show that the overhead supply from that group has been absorbed.

## 18.5 VWAP as an algorithm

![Figure 18.3. Illustrative. The same order spread across a day by a TWAP (equal pieces) and by a VWAP algorithm (pieces sized to the expected volume, heavier in the US session).](../images/ch32_twap_vwap.png)

*Figure 18.3. Illustrative. The same order spread across a day by a TWAP (equal pieces) and by a VWAP algorithm (pieces sized to the expected volume, heavier in the US session).*

A VWAP algorithm sizes each piece to the volume the market is expected to trade in that interval, using a profile of past days. It trades more when the book is deep and less when it is thin, so its pieces are a steadier share of the market. Its result is graded against the actual VWAP of the period.

| Strength | Weakness |
|---|---|
| Trades most when liquidity is deepest | Needs a reliable volume profile; crypto's profile shifts with news and weekends |
| Natural benchmark: the period's VWAP | Concentrates trading in busy hours, when the other large orders are also active |
| Smaller footprint in thin hours | Like TWAP, no view: it keeps trading into a trend |

## 18.6 Other execution methods

| Method | How it works | Best for | Risk |
|---|---|---|---|
| Percentage of volume (POV) | Trades a fixed share of the market's volume as it happens, for example 5% | Staying unnoticed whatever the volume does | Finish time unknown; can take days in a quiet market |
| Implementation shortfall (arrival price) | Starts fast and slows down, to stay close to the price when the decision was made | Orders with a short-lived reason | Pays more impact early |
| Iceberg | Shows only a small visible size; refills as it is hit | Large resting limits | The refill pattern can still be read |
| Scale or ladder | Many limits spread across a price range | Buying a zone rather than a time (Chapter 21) | May not fill if the zone is not reached |
| Chase or peg | A limit that follows the best bid or ask | Maker fees with a high fill rate | Ends up chasing a moving market |
| Liquidity seeking | Waits, then takes large size when depth appears | Thin markets | Needs fast data; mostly for professionals |

## 18.7 Choosing a method

| Situation | Method | Why |
|---|---|---|
| Small order, liquid market | One limit order, or market if urgent | Splitting adds nothing |
| Planned core change, no urgency | TWAP over hours, randomised, with a price limit | Low footprint; the price limit stops runaway buying |
| Large order in a market with a clear daily rhythm | VWAP or POV | Trades with the volume |
| Buying a sweep zone | Scale ladder (Chapter 21) | Price matters more than time |
| Urgent exit | Market or IOC in a few large pieces, reduce-only | Certainty matters more than cost |
| Exit of a large position in a thin market | Reduce-only TWAP plus resting sells above | Avoids crashing the book; the sells catch spikes |

## 18.8 Worked example: buying 30 ETH four ways

A trader wants to add 30 ETH, about 45,000 USDC at 1,500, to a core position. ETH's daily volatility is about 4% and the book is normal. The figures are estimates for comparison, not quotes.

| Method | Expected cost | Uncertainty (one s.d.) | Fill certainty | Comment |
|---|---|---|---|---|
| Market order now | about 0.15% (spread, impact, taker fee): about 70 USDC | None after the fill | Certain | Fine when the add is urgent |
| TWAP over 1 hour | about 0.07%: about 30 USDC | about 0.5%: about 210 USDC | Near certain | A good default |
| TWAP over 8 hours | about 0.06%: about 27 USDC | about 1.3%: about 600 USDC | Near certain | Only if a trend against you is unlikely |
| Limit ladder 1–3% below price | about 0.015% maker fee and a better price | Fill not guaranteed | Partial or none | Best price if a sweep comes; may miss the move |

The table shows that for an order this size the choice is mostly about timing risk, not impact. Spreading it over eight hours saves a few dollars of cost and adds hundreds of dollars of uncertainty. Splitting pays off when the order is large against the book; otherwise the question is when to buy, which is a trading decision, not an execution one.

## 18.9 Grading execution

| Benchmark | Measures | Use it for |
|---|---|---|
| Arrival price | Fill against the price when the decision was made (Chapter 17) | The total cost of trading, including delay |
| Period VWAP | Fill against everyone's average in the execution window | Grading a VWAP or TWAP algorithm |
| Close of the day | Fill against the daily close | Comparing with a rule that trades on the close |

Add two columns to the journal for large orders: the arrival price and the VWAP of the execution window. Over twenty orders the averages show whether the method is saving money or only feeling careful.

## 18.10 Pitfalls

- **A TWAP has no opinion.** If the market trends against it, it keeps trading. Give every long-running algorithm a price limit and a condition that cancels it.
- **News windows break the model.** Pause or avoid algorithms across major releases (Chapter 22).
- **Slippage caps can leave orders unfilled.** A capped piece that does not fill shifts size to later pieces, which may then trade at worse prices. Check the fill report, not only the status.
- **Exits must be reduce-only.** A TWAP sell without it can open a short once the position is closed (Chapter 19).
- **Visible patterns invite front-running.** Use randomisation and avoid round sizes and round times.

> **In one line.** Split an order when it is large against the book, not by habit; choose the method by urgency and liquidity, give it a price limit, and grade it against the arrival price and the VWAP.
