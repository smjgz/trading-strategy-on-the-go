# Preface

This book teaches crypto trading the way it is actually learned: one market, one position and one decision at a time. It grew out of trading sessions on BTC, ETH and SOL during a violent stretch of the 2026 market, and every idea in it is tied to a move that really happened. The aim is not to predict prices. The aim is to know, before you act, where you would be wrong, how much that would cost, and what you will do about it.

> **The aim of this book is simple:** help you **start easy**, **avoid the traps** that catch most newcomers, **trade with risk guards** in place, and **make fewer mistakes** along the way.

The techniques are general: market structure, sizing and discipline work in any market. But this book lives in the crypto world, and mostly in decentralised finance. Every example is a crypto market, the trades were placed on an on-chain exchange, and the positioning data that DeFi makes public, such as open interest, funding and liquidation levels, runs through the whole book. If you trade stocks or currencies you will still find the method useful; if you trade crypto, the examples are your own market.

It is written for two readers. The first is new to trading and wants a solid footing: what spot and perpetual futures are, how leverage and liquidation work, and how to read a chart without fooling yourself. The second already trades and wants a system: a playbook of setups, a way to size positions, and rules that keep a leveraged position alive through a crash.

## Why this book exists

The author is a long-term holder of ETH and SOL who, from early 2024, built a leveraged ETH position one small purchase at a time. Each step looked modest. Then the market fell by more than two thirds, and in early December 2026 a crash pushed the position to within reach of liquidation. The choices that followed, what to cut, where to put stops, when to add margin, when to do nothing, had to be made in real time, often in the middle of the night, with incomplete information.

This book is what came out of that. It is not a story told afterwards, with the ending known. The chapters were written while the trades were open, and the rules in them were tested against what the market did next. Where a read was wrong, the book says so. Where a rule saved money, it shows how much, and where a mistake cost money, Case 3 measures it fairly.

## The belief behind it

Underneath the charts and the rules sits a simple conviction: that open, borderless finance is the future. Crypto and DeFi let anyone, anywhere, hold their own money, move it across the world in minutes, and use markets that run in public, on rules that are the same for everyone and cannot be quietly changed. Transparency, immutability, trust that does not depend on a middleman, and fairness of access are not slogans here; they are why the author holds these assets for the long term. The road there will be volatile, and many projects will fail along the way. That is exactly why it is worth learning to travel it carefully: to stay in the game long enough to see that future arrive.

## How it was written

The book is a collaboration between a trader and an AI. The trader brought the charts, the positions, the questions and every decision. Claude, Anthropic's AI model, brought structure: reading the market as it moved, working through the arithmetic of leverage and liquidation, turning loose ideas into written rules, and keeping the record honest. Every trade in these pages was the trader's own choice, made with the trader's own money.

## What this book is not

It is not a signal service and it does not promise returns. Markets cannot be predicted reliably, and anyone who says otherwise is selling something. What can be controlled is how much you risk, where you admit you were wrong, and whether you survive long enough for your view to matter. That is what this book is about.

## How the book serves that aim

| Goal | Where the book delivers it |
|---|---|
| Start easy | Chapter 1 describes how the market behaves, Chapter 2 explains spot and perps from zero, and Chapter 3 walks from a bank account to DeFi step by step, with the tools to use |
| Avoid traps | The common traps in Chapter 3, the no-trade list in Section C, and the real mistakes measured in Case 3 |
| Trade with risk guards | Sizing from the stop (Chapter 23), leverage control (Chapter 29), the core rules and setup cards of Section C, and the pre-trade checklist in Appendix A |
| Make fewer mistakes | The trade journal and psychology (Chapter 35), what to do when setups fail (Chapter 37), and case studies that show each lesson under real pressure |
| Trade by rules | Execution algorithms such as TWAP and VWAP (Chapter 18), and systematic strategies with honest backtesting (Chapter 34) |
| Manage a whole portfolio | Sharpe, Calmar, drawdowns and scenario analysis (Chapter 26), and VaR across several assets with risk profiling (Chapter 27) |

## How the book is organised

| Part | What it covers | Read it when |
|---|---|---|
| Section A · Foundations | How crypto markets behave, their cautions and the on-chain future; spot and perpetual futures from zero; getting started from fiat to DeFi, with Hyperliquid and the book's tools; the core ideas of levels, sweeps, regimes, leverage and positioning | You are new, or want a refresher |
| Section B · Skills | Chapters on market structure, past crypto cycles, five years of market regimes in numbers, weekly, monthly and yearly calendar cycles, risk, psychology, execution, execution algorithms and backtesting, performance measures, portfolio VaR and risk profiles, leverage control, events, long-term holding, stop hunting, trading fundamentals and the outlook for crypto and its markets | You want to trade with a method |
| Section C · The playbook | Rules and setup cards: when to enter, where the stop goes, when not to trade | You are about to place a trade |
| Section D · Case studies | Real episodes reviewed in depth: a crash, the patterns it produced, a three-year look back, and the second leg down | You want to see the ideas under pressure |
| Appendices | Formulas and checklists, questions and answers, and the trade log behind the case studies | You need a number, an answer or the raw record |

## How to read it

- **New to trading:** read Chapters 1–4 first, then Chapters 5, 23 and 35 (structure, sizing, psychology). Trade small or on paper until the Section C checklist feels natural.
- **Already trading:** skim Section A, then go to Chapters 29 (leverage control) and 30 (cost of carry), and build your own version of the playbook in Section C.
- **Setting up:** Chapter 3 covers the path from a bank account to DeFi and the two companion tools, [walletinvent.ar.io](https://walletinvent.ar.io) for your wallet and trading and [cryptoinvent.ar.io](https://cryptoinvent.ar.io) for charts.
- **Thinking of automating:** read Chapters 18 and 34 before writing a bot; a backtest that is not tested out of sample usually describes the past.
- **Under pressure:** go straight to the pre-trade checklist in Appendix A and the core rules in Section C.

> None of this predicts the future. Structure shifts the odds and tells you **where you are wrong**. The stop and the position size do the real work.

> **Disclaimer.** This book is a personal learning record and is for education only. It is not financial, investment or trading advice. Trading crypto and leveraged derivatives carries a high risk of loss, including losing more than your initial margin through liquidation. Prices, levels and positions shown are examples from the author's own sessions, may be approximate, and are not recommendations. Every decision, and its outcome, rests with the reader. Consider your own situation and, where appropriate, seek independent professional advice.

*Semaj G, December 2026*

© 2026 Semaj G. *Trading Strategy On The Go* is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). You may share it unchanged, for non-commercial purposes, with credit and a link to the original: [github.com/smjgz/trading-strategy-on-the-go](https://github.com/smjgz/trading-strategy-on-the-go).
