# Risk and position management

## My portfolio is ~1.34× overall. Why does the ETH account still look risky?

Because liquidation is decided per margin account, not per portfolio. With 20 ETH perp and 800 SOL spot held separately (6 Dec), total exposure ~74.8k on ~55.7k of equity is a moderate ~1.34×, but the ETH account alone runs ~3.1–3.5× and can be liquidated while the SOL sits untouched. The SOL spot (confirmed: a separate account) is the portfolio's reserve: selling part of it and depositing USDC into the perp account lowers ETH leverage without changing ETH exposure. Agreed priority: this lever comes **last**, after the stop ladder and plan trims, and only with stronger signal support: at least two of (a) ETH liquidation buffer under 20% while structure is intact (sweep risk, not a breakdown), (b) SOL above the 67% band, (c) a confirmed ETH uptrend with ETH/SOL turning up, (d) SOL thesis score ≥ 2.

## Is 'buy low, sell high' the wrong slogan for a long-term leveraged holder?

Mostly, yes: nobody knows the low or the high in advance, and trying to catch them on a leveraged position is how averaging down becomes forced selling. A better summary of the rules in this book: **add with a confirmed trend, reduce when structure breaks, trim into euphoria.** The first two are trend-following (you pay a little worse price for evidence); the third keeps one contrarian element, because the cycle top is where leverage and funding are most dangerous. Avoid calling it 'pump and dump': that is the name of an illegal manipulation scheme.

## What is a proper size for a standalone range trade inside the leveraged account?

Take the smaller of two numbers. **Risk size** = risk budget ÷ stop distance, with a budget of 0.5–1% of the account that carries the trade (ETH account equity ~8.9k on 6 Dec → ~45–90 USDC; with a ~30-point stop, 1.5–3 ETH). **Liquidation cap** = the largest size that keeps every ladder layer ≥20% above liquidation (adding at ~1,425: 1 ETH → liq ~999, 22%; 2 ETH → ~1,020, 20%; 3 ETH → ~1,039, 17%, too much). So the cap is ~1.5–2 ETH for buy-first range trades. Sell-first range trades (sell part of the existing position at the top, buy back at the bottom) reduce risk first and can be larger (the 5 ETH version). A setup that passes the checklist (range width ≥ 3× ATR, target ≥ 2R, edges tested at least twice, BTC not trending against it) is worth taking when you can place all orders at once; skipping one now and then costs little, because the edge only shows over many trades.

## So: trim in downtrends, add in uptrends, keep leverage under a threshold?

Yes, that is the core of constant-risk position management, with three numbers kept separate. **Leverage ceiling** (2.5× here, liquidation ~39% below price) decides whether you may add. **Stop buffer** (each stop ≥20% above the liquidation it protects) decides where the stops sit. **Long-term target** (1.3–1.5×, rule 7, deferred) is where the position should end up. Two refinements stop it becoming a whipsaw machine: trims fire on **structure breaks** (and are mostly permanent), adds fire only on **confirmed** trend and only up to the ceiling. The gap between those triggers is the hysteresis that keeps you from selling low and buying high every swing.

## How do I stay in, keep risk moderate, and still add when the uptrend confirms?

Two facts first. At ~3.5× effective leverage you are already heavily exposed to an uptrend: on 6 Dec, a move from 1,343 to 1,700 would roughly double equity with no adds. And adding at higher prices with no cash raises liquidation. So use **pyramiding at a leverage ceiling**: let rising price lower leverage first; add only after a confirmed trend (hourly acceptance above the last lower high, a held retest, BTC confirming), and only enough to bring leverage back to the ceiling, e.g. 2.5×. With 20 ETH that ceiling is reached near ~1,595: adds are ~2 ETH at 1,700, ~3 ETH at 1,800, ~6 ETH at 2,000, and liquidation stays ~39% below price each time. Raise the stop ladder under each new higher low. Adds grow with profits, never with hope, and risk never rises above where it is today.

## With zero cash, when is there a re-entry (adding ETH back)?

Re-entry needs both a **signal** and **capacity**. Signals: a trend shift (hourly acceptance above the last lower high, ~1,425 on 6 Dec, with BTC confirming), or a sweep and reclaim after a ladder stop fires. Capacity: with no cash, every ETH added on the perp raises debt and liquidation. Keeping liquidation ≤ ~1,000 allowed only ~1 ETH at 1,425, because adds at higher prices carry more debt per ETH. So the realistic re-entries are: (1) buying back a stopped-out 5 ETH after a quick sweep and reclaim (liquidation returns to roughly where it was); (2) spot buys when cash arrives; (3) later, once price rise has cut leverage a lot. A rising price already increases your exposure value; that is the zero-cash way to "re-enter".

## What is the optimal stop ladder for 20 ETH with liquidation at 976 and no cash?

Three rules shape it: (1) each trigger stays at least ~20% above the liquidation it protects, even after ~2% slippage (trigger ≥ liq ÷ 0.8); (2) triggers sit **below** structure and round numbers, so an ordinary sweep of 1,100 or 1,000 doesn't fire them; (3) steps are wide and few, because every fill is a permanent sale and small, tight steps get wicked out. Result: 5 ETH below 1,220 (under the 1,243 low) → liq ~887; 5 ETH below ~1,085 → liq ~777; 5 ETH below ~960 → liq ~575. The last 5 ETH are an unstopped core, roughly spot-like, with liquidation ~55% below price. Smaller 2.5 ETH steps keep more ETH but leave only ~21% buffers at the bottom, a worse trade for longevity.

## A stop is already in place below the low. Can I skip the trim the plan just triggered?

You can, but the stop and the trim do different jobs. The **stop** is insurance for the disaster case: it only fires if the low breaks, and it sells lower, possibly with slippage. The **trim** acts on a signal (a rejection at broken support) while price is still higher. In the 5 Dec case, skipping it cost little if the stop fired: liquidation ~887 instead of ~860, about 400 USDC of equity. The real risk is psychological: overriding a rule the moment it triggers turns a rule into hope. If you hold, replace the trim with a new **written condition**, for example a reduce-only limit sell at the retest, or a trim on the next hourly close below the last low.

## Liquidation was close: keep adding funds, reduce the position, or swap to something else?

The problem was not the size of the loss but **where** liquidation sat: at ~1,327, inside the 1,310–1,360 sweep zone under the April 2025 low. Any obvious sweep would have liquidated you. The fix was to move liquidation **below the sweep zone** with ~20% distance, by reducing size in pieces and later adding margin. See Case 1.

## When price falls we de-risk, when it rises we add: isn't that buy high, sell low?

It feels like it, but you are buying **confirmation** and selling **broken theses**. Effective leverage rises as price falls, so cutting size on the way down keeps risk constant. The guard against whipsaw is to make reductions mostly permanent and buy back only when it is the better option: lower after a sweep and reclaim, or in stages as higher timeframes confirm. Use a ceiling on leverage, not a fixed target.

## If we wait for a confirmed breakout, aren't we buying high?

Yes, slightly higher, by design. You pay a few points for proof that buyers accepted the level, and in exchange you avoid most fake-outs. On 5 Dec the close rule avoided three failed breakouts in one day.

## Is all this only protecting against liquidation, not making money?

First survive, then profit. A liquidated position can never recover; a de-risked one keeps its upside. The goal is to come out of the crash with the position intact and rebuild exposure at better odds. The 12.5 ETH sold at ~1,551 average kept ~1,830 USDC of drawdown off the position at ETH ~1,405.

## If it bounces and I buy back, then it falls again and I sell again: how is that a good strategy?

Each round trip is an insurance premium. It is worth paying while liquidation is near a sweep zone, and not worth paying once it is safely far away. Reduce the premium by using fewer, larger decisions at structural levels, and by buying back on confirmation rather than on every bounce.

## Cash arrives: buy spot at 1,380, or add it as margin?

Margin first. 3,000 USDC as margin moved liquidation from ~1,215 to ~1,103 (back to ~20% away). Spot would add exposure, leave liquidation at ~1,215, and a spot stop would sell at the same moment the perp is under pressure. Safety first, then exposure with new cash.

## Keep the cash outside as a backup, or deposit it?

A backup only works if it can reach the exchange faster than the market moves. On 5 Dec ETH fell 12% in 30 minutes, and the cash needed hours to unlock. Outside cash is acceptable while you are awake with stops in place and a written trigger to deposit; deposit before sleeping and before weekends. Margin can be withdrawn later.

## Only one stop allowed: move it from 1,295 to 1,315?

No. 1,315 sits only 7 points under the 1,322 low, inside a normal sweep, so it would likely sell at the exact bottom of a double bottom. 1,295 fires only on a decisive break. For more protection from one stop, increase its **size** (7.5 ETH instead of 5), not its trigger.

## Why not open short trades in the range alongside the long?

On Hyperliquid one coin has one net position, so a short simply reduces the long. Reducing is fine as de-risking, but treating it as a separate bet invites selling low in a range and buying back higher. Keep one clear plan for the core, and size any trading piece separately.

## The buyback setup was cancelled. Does that mean I should sell?

No. A failed buy trigger means there is no reason to add, not a reason to cut. The core is managed by the guardrail (liquidation ≥20% away and below the sweep zone), which still held at 1,103.4 (~20.7% below 1,392). Selling just above 1,357–1,378 support is the worst risk/reward spot in the range (equal odds, little extra safety). Sell only when the disaster stop fires (below 1,295), when the guardrail breaks, or optionally into strength when a bounce fails at resistance (~1,450–1,550).

## For a long-term holding, how do I define the exit?

Not with a chart stop on daily noise. A long-term position has three exits: a **thesis exit** (measurable signals, written in advance, that the reason for holding is gone; price alone is not one), a **survival exit** (needed because leverage can end the position before the thesis plays out: the guardrail, the disaster stop, the margin buffer), and a **review exit** (scheduled thesis checks, trimming into euphoria, adding in capitulation). See the Long-term thesis card in Section C.

## I held mostly spot with minimal margin. Why did margin become a problem after 5k → 1.5k?

A perp's size in ETH stays fixed while equity shrinks with price, so effective leverage rises on the way down. Under portfolio margin the spot collateral falls at the same time as the perp loses, and liquidation gets pulled toward price when the market is weakest. Fix: size leverage for a crash price, cap effective leverage, check monthly and after every −20% move, rebalance early, and keep the long-term core in spot (Core rules, hard rule 7).

## Should I swap ETH spot into equal-notional ETH perp to free capital?

It keeps ETH exposure the same but adds liquidation risk and funding cost (~11%/yr baseline) to a part of the position that had neither. Under portfolio margin it also raises effective leverage. For a long-term core, spot is the safer vehicle; convert only with a clear purpose and the guardrail checked after the change.

## When can I remove margin? If the trend is up, isn't it fine to keep holding?

Remove margin only while the stress test still passes: liquidation stays below a crash price (another −70% or below the cycle low) and leverage stays under the cap. A rising trend lowers leverage, which is when withdrawing is safest; but the next −70% does not announce itself, so size for it rather than for the trend.

## Instead of one full-size trade, should I split it into smaller shots (e.g. 1/16 × 4)?

Splitting across structural levels improves the average price and reduces regret, but every piece needs its own stop and the total risk must still fit one risk budget. Splitting at random prices only adds fees and decisions.

## Why not run 'test' short trades in the range alongside the long?

On a one-net-position exchange a short simply reduces the long, so it is de-risking, not a separate bet. Short only where reducing makes sense structurally (resistance, failed breakout), never as a hedge-for-fun in the middle.

## Why not short (reduce) 2.5 right now?

Reductions belong at structural levels or when a rule triggers. Selling into the middle of a move or just above support gives poor risk/reward; the better prices are at resistance or when the guardrail requires it.

## Why defer the leverage cap instead of enforcing it now?

The position was built before the rule existed and is far above the cap; enforcing it at a crash low would force large sales at the worst prices. Decision (5 Dec): keep the cap as a documented target, decide each action on the best option, and keep the 20% liquidation buffer (hard rule 1) in force. Adopt the cap later, stepping down via new cash, bounces and moving the core toward spot.

## Is there a short-and-buy-back signal?

Not at the range floor (5 Dec 20:07, ETH ~1,374): selling at support has the worst risk/reward. Two valid signals: (A) a failed bounce at resistance (~1,400–1,410), sell 2.5, buy back at the floor or the sweep zone, invalid above ~1,425; (B) an accepted breakdown below 1,360 with a failed retest, buy back at ~1,325–1,335, invalid above ~1,378. A is better: higher price, bigger reward. See Card 5.

## Price is testing the low again. Should the disaster stop (7.5 ETH below 1,295) change?

No (5 Dec 20:27, ETH ~1,340). It sits below both the 1,322 low and the 1,310 bottom of the sweep zone, so sweeps of the zone don't trigger it, and it fires only on a real break. If it fills near 1,290, liquidation moves to ~1,024, about 20% below the fill. Moving it up (e.g. 1,310–1,320) would put it inside the sweep zone; moving it down would let liquidation get closer before acting. Change it only if the structure changes (a new low below 1,322) or the margin changes.

## The disaster stop filled. What is the new protection?

Re-anchor it to the buffer rule: the trigger is the price where liquidation would reach 20% away (liq ÷ 0.8). With 20 ETH and liquidation 976.28 that is ~1,220, which is also below the new low (1,264) by about one ATR. New stop: close 5 ETH below ~1,220, reduce-only stop market; if filled near 1,215, 15 ETH remain and liquidation moves to ~888 (~27% away). Each time a disaster stop fills, set the next one the same way.

## With zero cash left, what keeps the position alive the longest?

Four things: (1) the stop ladder below each new low, so a break reduces size before liquidation; (2) no added exposure, and buybacks only with liquidation still ≥20% away; (3) trimming perp into strength, e.g. 5 ETH on a bounce to ~1,350 moves liquidation from 976 to ~842, which buys far more time than selling at the lows; (4) watching funding, which is paid from margin and raises liquidation slowly (~140 points a year at the ~11% baseline on 20 ETH; it helps while funding is negative). Over time, aim for near-1× effective leverage.

## If ETH bounces to 1,350, gets rejected and falls back to 1,320, what then?

It depends on how it reached 1,350. Wick only (no 1h close above ~1,322): a rejection at broken support; trim 5 ETH on the 1h close back below ~1,322, or below ~1,310 at the latest. 1h close above ~1,322 first: the drop to 1,320 is a retest of a reclaimed level; hold while 1h closes stay above ~1,310, and trim only if one closes below. The exact trim price matters little for survival (5 ETH at 1,350 → liquidation ~842; at 1,320 → ~853); trimming on confirmation matters more.
