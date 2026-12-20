# Chapter 31 · Trading crypto and stock perps on Hyperliquid

Hyperliquid began as an exchange for crypto perpetual futures. By 2026 the same order book also lists perps on stocks, stock indices, commodities and currencies, and these markets now carry a large share of its volume. This chapter explains how the venue is put together, what changes when the underlying is a share rather than a coin, how a stock perp differs from owning the stock, and how to fund an account step by step. Chapter 2 covers how a perp works in general, and section 3.5 gives the short introduction to Hyperliquid.

## 31.1 How Hyperliquid is put together

| Layer | What lives there | What you do there |
|---|---|---|
| HyperCore | The on-chain order book: perps, spot markets, margin accounts, lending, vaults | Trade, hold margin, place orders |
| HyperEVM | An Ethereum-style smart-contract chain: ERC-20 tokens, native USDC, DeFi apps | Receive bridged USDC, pay gas in HYPE, use apps |
| Native perps | Crypto perps listed by Hyperliquid itself (BTC, ETH, SOL and many more) | Margin account usually labelled crypto |
| HIP-3 builder markets | Perps deployed by third parties on the same engine, such as the xyz markets for stocks, indices, commodities and FX | Separate margin per builder dex, unless you use a Unified Account |

- **One address, two layers.** HyperEVM and HyperCore share the same 0x address. Money arrives on HyperEVM as an ordinary token and is moved into HyperCore to trade; it can be moved back the same way.
- **USDC is the collateral.** Every perp, crypto or stock, is margined and settled in USDC. Circle issues native USDC on HyperEVM, so it can be moved in from other chains with Circle's burn-and-mint transfer (CCTP) rather than a wrapped bridge token.
- **HIP-3 is permissionless listing.** A builder stakes HYPE, chooses the oracle and the market settings, and runs its own perps exchange on Hyperliquid's engine. Trade.xyz is by far the largest, with most of the open interest in these markets; others list pre-IPO companies, commodities and indices.

## 31.2 Crypto perps on Hyperliquid

- **Funding is paid every hour**, not every eight hours as on many centralised exchanges, so the cost of carry builds steadily rather than in three lumps a day (Chapter 27).
- **Leverage caps are set per coin** and shrink as a position grows. Cross margin shares one balance across positions; isolated margin limits a position's loss to the margin you put behind it.
- **Everything is public.** Positions, liquidation prices and trigger orders can be read by anyone, which is why obvious stop and liquidation clusters attract sweeps (Chapters 19 and 20). Rest orders where the crowd is not.
- **The order book runs 24/7**, including weekends, when depth is thinner and wicks are larger (Chapter 11).

## 31.3 Stock perps: what is new

A stock perp tracks the price of a listed share or index, settles in USDC and never expires. You can go long or short with leverage, at any hour. The price is anchored by an oracle that the builder chooses and by funding, exactly as for a crypto perp. Three things are different.

- **The underlying market closes.** While the stock exchange is open, the oracle has a live share price. At night, at weekends and on holidays it does not, so the perp is priced by its own order book and funding. When the exchange reopens, the perp is pulled back to the real price; if news broke in between, that can be a gap straight through stops and liquidation prices.
- **Lower leverage, wider moves on news.** Builders set leverage by market. On trade.xyz in late 2026, index perps allowed up to 30–50x and single stocks around 10x. Single stocks move 5–15% on earnings in one print, so the sizing rules of Chapters 22 and 26 matter more, not less.
- **Builder risk.** Each HIP-3 market depends on its builder's oracle and settings. A bad price feed, a halted market or a delisting affects only that builder's markets, but it affects all of them. Most stock-perp volume sits with one builder, which is a concentration to keep in mind.
- **Corporate events.** Dividends, splits and spin-offs are handled by the contract's rules, through funding or price adjustments, not by paying you as a shareholder. Read a market's specification before holding through one.

## 31.4 A perp is not a share

|  | Owning the stock (or an ETF) | Stock perp on Hyperliquid |
|---|---|---|
| What you hold | A share of the company, held by a broker or custodian in your name | A contract that pays the price change; no shares anywhere in your name |
| Dividends and votes | Cash dividends, voting rights, rights issues | None; dividend effects show up in funding or price adjustments |
| Trading hours | Exchange hours, plus some pre- and after-market | 24/7, with off-hours prices set by the perp's own market |
| Leverage | None in a cash account; margin accounts at a broker | Built in, chosen per position |
| Going short | Borrow the shares, pay a borrow fee, can be recalled | As easy as going long |
| Holding cost | Fund fee for an ETF; none for a share | Funding, paid or received every hour, for as long as you hold |
| Worst case | The share falls; no forced sale in a cash account | Liquidation of the margin, including on a gap at the open |
| Access | A broker account, identity checks, local market rules | A wallet and USDC; check that your country allows it |
| Counterparty | Broker, custodian and investor-protection schemes | The protocol, the builder's oracle and smart-contract risk; no investor protection |

Neither is better in general; they do different jobs. Owning shares is for holding a business over years, with the income it pays and no risk of a forced sale. A stock perp is a trading and hedging tool: short a market you fear, react at a weekend, trade an index next to your crypto from one USDC balance, or hedge a stock portfolio without selling it.

## 31.5 What holding costs: an illustration

Assume a year in which a Nasdaq-100 style index rises 10%, and $10,000 of exposure held throughout. Funding on stock perps varies with demand; the 6% a year used here is an assumption for illustration, not a forecast, and fees are rounded.

| Position | Money put up | Price gain | Income or cost | Result | What could end it early |
|---|---|---|---|---|---|
| Index ETF | $10,000 | +$1,000 | +$70 dividends, −$20 fund fee | about +$1,050 | Nothing; you can wait out any fall |
| Perp at 1x | $10,000 USDC | +$1,000 | −$600 funding, −$10 trading fees | about +$390 | Practically nothing, unless the funding runs higher |
| Perp at 5x | $2,000 USDC | +$1,000 | −$600 funding, −$10 trading fees | about +$390 on $2,000 | A fall of roughly 18–19% at any hour, or a gap at the open |

- **Leverage multiplies the return on margin, not the return on exposure.** The 5x position earns the same dollars as the 1x one; it simply ties up less money, and it can be wiped out by a move the ETF holder would sit through.
- **Funding is the hidden price of a perp held for months.** For a long-term holding, compare the funding you pay with what owning the asset costs. The same logic decides how to hold crypto long-term (Chapters 27 and 39).
- **Spare USDC can work.** Margin you do not need can be lent on HyperCore or kept in spot, which narrows the gap with the ETF, but it adds lending risk.

## 31.6 Getting started with Wallet Inventario

![Figure 31.1. Funding a Hyperliquid account: USDC is moved to HyperEVM with Circle's burn-and-mint transfer, then into HyperCore, then to the perps account you want to trade.](../images/hl_flow.png)

*Figure 31.1. Funding a Hyperliquid account: USDC is moved to HyperEVM with Circle's burn-and-mint transfer, then into HyperCore, then to the perps account you want to trade.*

Wallet Inventario (walletinvent.ar.io) is the wallet used throughout this book (section 3.7). It is watch-only: it builds each transaction, and you sign it on a separate device, the Vault app, a hardware signer or a Keystone, by QR code or USB. The whole path below happens inside it.

| Step | In the app | Notes |
|---|---|---|
| 1. Add your wallets | Add the source-chain address that holds your USDC (for example Arbitrum, Base or Solana) and an EVM address for HyperEVM | Paste or scan the address; no keys go into the app |
| 2. Bridge USDC to HyperEVM | Use the Circle (CCTP) bridge: the first step is signed on the source chain, then Complete is signed from the receiving HyperEVM wallet | Standard is free apart from gas; Fast costs a small fee; an unfinished bridge can be resumed from its transaction hash |
| 3. Get a little HYPE for gas | Swap or bridge a small amount of HYPE to the HyperEVM address | Needed for HyperEVM transactions such as Complete and step 4 |
| 4. Move USDC to HyperCore | On the HyperEVM wallet, move USDC across to HyperCore at the same address | Only HYPE, USDC and linked tokens can cross; the way back is a signed message and needs no gas |
| 5. Fund the perps account | Move USDC from Spot to the crypto account or to a builder dex such as xyz | With a Unified Account one balance backs all perps, so there is nothing to move |
| 6. Trade | Open + PERP: market or limit, leverage, cross or isolated, optional take-profit and stop, TWAP or scale orders | Start small; check the market's leverage cap and funding first |

- **Test with a small amount first**, end to end, including a withdrawal. Circle notes that the first withdrawal or transfer out of HyperCore carries a one-time 1 USDC activation fee.
- **Check the recipient address on the signer before you approve.** A bridge cannot be reversed if the address is wrong.
- **Bridges are public.** They do not separate the sending wallet from the receiving one; anyone can link them on an explorer.
- **Mind the hours.** Before holding a stock perp over a weekend or an earnings date, size it for a gap, keep the liquidation far away, and prefer resting orders to tight stops (Chapter 19).

> **In one line.** A stock perp gives you the price, 24/7, with leverage and an easy short, in exchange for funding, liquidation risk and no shareholder rights. Own the shares to hold a business; use the perp to trade, hedge or react, and fund it in a few signed steps from any USDC chain.

Sources: Nansen, HIP-3 explained · The Block, HIP-3 share of volume · HIP-3 open interest, Nov 2026 · DefiLlama, trade[XYZ] markets · Circle, CCTP on HyperCore · Direct stocks vs perps · Wallet Inventario help
