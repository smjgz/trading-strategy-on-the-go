# Chapter 29 · Options trading: fundamentals, Greeks and pricing

An option is a contract that gives a right without an obligation. That one difference from a future changes everything: losses can be capped, time becomes a cost or an income, and volatility itself becomes something to trade. The examples use ETH at 1,450, a 30-day expiry and 70% implied volatility, a normal level for ETH in a nervous market.

## 29.1 The vocabulary

| Term | Meaning |
|---|---|
| Call / put | The right to buy (call) or sell (put) the underlying at the strike |
| Strike | The agreed price |
| Expiry | When the right ends. Most crypto options are European: exercised only at expiry, usually cash-settled |
| Premium | The option's price. The buyer pays it and can lose no more; the seller receives it and can lose much more |
| In / at / out of the money | A call is in the money when price is above the strike, at the money near it, out of the money below it (reversed for puts) |
| Intrinsic value | What the option would pay if exercised now |
| Time value | Premium minus intrinsic value: the price of what might still happen before expiry |
| Implied volatility (IV) | The volatility that makes a pricing model match the market price; the market's forecast of future swings |
| Open interest | The number of contracts outstanding at a strike |

## 29.2 Return curves

The payoff at expiry is a hockey stick: flat on one side of the strike, sloped on the other. Before expiry the curve is smooth, because time value is still left. The four basic positions are mirror images of each other.

![Figure 29.1. The four basic positions on ETH, strike 1,450 (call premium ~118, put premium ~113). Solid: profit or loss at expiry. Dashed: value 30 days before expiry.](../images/options_payoff.png)

*Figure 29.1. The four basic positions on ETH, strike 1,450 (call premium ~118, put premium ~113). Solid: profit or loss at expiry. Dashed: value 30 days before expiry.*

| Position | Maximum gain | Maximum loss | Breakeven at expiry |
|---|---|---|---|
| Long call | Unlimited | Premium (~118) | Strike + premium (~1,568) |
| Long put | Strike − premium (~1,337) | Premium (~113) | Strike − premium (~1,337) |
| Short call | Premium | Unlimited | ~1,568 |
| Short put | Premium | Strike − premium | ~1,337 |

## 29.3 Common strategies

![Figure 29.2. Four common structures at expiry. Green: profit; red: loss.](../images/options_strategies.png)

*Figure 29.2. Four common structures at expiry. Green: profit; red: loss.*

| Strategy | Built from | View | Trade-off |
|---|---|---|---|
| Protective put | Own ETH, buy a put below price | Hold, but cap the downside | Costs the premium (~49 for a 1,300 put, ~3.4%) |
| Covered call | Own ETH, sell a call above price | Flat to mildly up | Earns ~63 for a 1,600 call; gains above 1,600 are given up |
| Collar | Protective put + covered call | Hold through a storm cheaply | The call pays for most of the put; upside capped |
| Bull call spread | Buy 1,450 call, sell 1,600 call | Up, but not far | Costs ~55; maximum gain ~95 |
| Long straddle | Buy call and put at 1,450 | Big move, either way | Costs ~231; needs a move beyond ~1,219 or ~1,681 |
| Short strangle | Sell out-of-the-money call and put | Quiet market | Small steady income, large losses in a breakout |

## 29.4 The Greeks

The Greeks measure how an option's value changes when one input changes. For the 30-day at-the-money ETH call (value about 118):

| Greek | Measures | Example value | In plain words |
|---|---|---|---|
| Delta | Change in value per 1 USDC move in ETH | 0.55 | Behaves like 0.55 ETH right now |
| Gamma | Change in delta per 1 USDC move | 0.0014 | A 10 USDC rise lifts delta by about 0.014 |
| Theta | Value lost per day, all else equal | about −2.0 per day | The rent paid to hold the option |
| Vega | Change in value per 1 point of implied volatility | about 1.6 | IV from 70% to 80% adds about 16 |
| Rho | Change in value per 1 point of interest rates | small | Rarely matters for short crypto options |

![Figure 29.3. Delta, gamma and theta of an ETH call (strike 1,450) as price changes, at 30, 7 and 1 day to expiry. Near expiry, gamma and theta concentrate around the strike.](../images/options_greeks.png)

*Figure 29.3. Delta, gamma and theta of an ETH call (strike 1,450) as price changes, at 30, 7 and 1 day to expiry. Near expiry, gamma and theta concentrate around the strike.*

- **Gamma and theta are two sides of one coin.** An option buyer is long gamma (profits from big moves) and pays theta every day; a seller collects theta and is short gamma (loses on big moves). There is no free side.
- **Time decay accelerates.** The same option with 7 days left loses about 4 USDC a day instead of 2.
- **Delta hedging** means holding −delta of the underlying against an option so that small moves cancel. What is left is a bet on volatility: realised moves larger than implied volatility favour the long-gamma side.

## 29.5 Pricing: Black–Scholes and its limits

```
C = S·N(d1) − K·e^(−rT)·N(d2)        P = K·e^(−rT)·N(−d2) − S·N(−d1)  
d1 = [ln(S/K) + (r + σ²/2)·T] ÷ (σ·√T)        d2 = d1 − σ·√T
```

S is the price, K the strike, T the time to expiry in years, r the interest rate, σ the volatility and N the normal cumulative distribution. The model prices an option as the discounted expected payoff if prices move randomly with constant volatility. With S = K = 1,450, T = 30 days, σ = 70% and r = 4%, the call is about 118 and the put about 113. A quick check for at-the-money options: premium ≈ 0.4 × S × σ × √T, here about 116.

- **Put-call parity:** call − put = S − K·e^(−rT). If it does not hold, there is a riskless trade, so in practice it does.
- **What the model gets wrong:** volatility is not constant, prices jump, and tails are fat (Chapter 24). Traders keep the formula but change the volatility for each strike and expiry.
- **The smile and skew:** implied volatility plotted against strike is not flat. After crashes, crypto puts usually trade at higher IV than calls (downside skew): insurance costs more when everyone wants it.
- **Term structure:** short-dated IV jumps around events; long-dated IV moves more slowly.
- **Other models:** binomial trees handle early exercise; stochastic-volatility and jump models fit the smile better. For a trader, understanding Black–Scholes and its limits is enough.

## 29.6 Options in practice in crypto

- Crypto options trade on specialised centralised venues, on regulated futures exchanges, as options on spot ETFs, and in on-chain protocols. Liquidity is concentrated in BTC and ETH, near-dated expiries and round strikes.
- Spreads can be wide away from the money; use limit orders and check the bid and ask on every leg.
- Buying options is the gap-proof way to insure a holding (Chapter 28); selling them is a business that earns small, steady premiums and occasionally loses a large amount.
- Implied volatility often collapses after a scheduled event ('IV crush'): an option bought before the news can lose value even when the price moves the right way.

> **In one line.** Options turn price, time and volatility into separate bets: know which of the three you are long or short before you trade.
