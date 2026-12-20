# Chapter 3 · Getting started: from fiat to DeFi

Chapter 2 explained what you trade. This chapter is about how to get there: turning ordinary money into stablecoins, moving them into a wallet you control, and putting them to work in decentralised finance (DeFi), with Hyperliquid as the main example. Along the way it lists the ten traps that catch most newcomers, and it ends with the two tools used throughout this book, one for your wallet and trading, one for charts.

## 3.1 The path at a glance

| Step | Where | What you do | Watch out for |
|---|---|---|---|
| 1. Fiat in | An exchange (Coinbase, Binance…), a local provider (StraitsX…) or an app on-ramp (MoonPay…) | Verify your identity (KYC), deposit by bank transfer or card | Use a provider licensed where you live; card deposits cost more |
| 2. Buy stablecoins | The same CEX | Buy USDC (or another major stablecoin) and a little of the gas token you will need | Market orders on thin pairs; check the spread |
| 3. Withdraw to self-custody | Your own wallet | Send to your own address on a supported network | Wrong network or address; always test with a small amount first |
| 4. Into DeFi | Hyperliquid or another protocol | Deposit or bridge the stablecoins, then trade | Fake sites, unlimited token approvals, bridge risk |
| 5. Fiat out | Back to the CEX | Reverse the path: withdraw to the CEX, sell, withdraw to the bank | Keep records for tax; allow time for checks |

## 3.2 On-ramps: exchanges and payment providers

A centralised exchange is a company that holds your money and runs the order book for you. It is the easiest bridge between a bank account and crypto, and for most people the only practical one. Choose one that is licensed or registered in your country, enable two-factor authentication with an authenticator app (not SMS), and add a withdrawal allowlist so funds can only go to addresses you have approved.

There are several kinds of on-ramp. The right one depends on where you live, how much you are moving and how quickly you need it. Availability, fees and licensing differ by country, so check each provider's status where you are before you sign up.

| Type | Well-known examples | Best for | Trade-offs |
|---|---|---|---|
| Global exchanges | Coinbase, Binance, OKX, Kraken, Bybit | Larger amounts, low trading fees, many networks to withdraw on | Full identity checks; the service on offer varies by country |
| Regional and stablecoin providers | StraitsX (Singapore: XSGD, XUSD), other locally licensed exchanges | Cheap local bank transfers into stablecoins | Fewer coins and networks |
| Payment on-ramps inside apps | MoonPay, Transak, Ramp, Coinbase Onramp | Small first purchases by card, Apple Pay or Google Pay, delivered straight to your wallet | Higher fees and spreads; limits per purchase |

A common pattern is to use a payment on-ramp once to get started, then move to an exchange or a local provider for regular, cheaper transfers. Whichever you choose, the provider handles the identity checks and the banking side; your wallet stays a pure DeFi tool.

Treat a CEX as a doorway, not a vault. While coins sit there, they are the exchange's promise to pay you. Exchanges can freeze withdrawals, be hacked, or fail. Move what you do not need for immediate trading into self-custody.

## 3.3 Self-custody: your keys, your coins

A self-custody wallet holds the keys that control your coins. Nobody can freeze them, and nobody can recover them for you. The **seed phrase** (usually 12 or 24 words) is the master key: anyone who has it owns everything.

- Write the seed phrase on paper or metal, keep it offline, and never type it into a website, a chat or a photo.
- Keep signing away from the device you browse on: a hardware wallet, or a separate offline signing device.
- Bookmark the sites you use and open them only from the bookmark. Most losses start with a fake link.
- Read what you sign. A token **approval** lets a contract spend your tokens; revoke approvals you no longer need.
- Send a small test first whenever the address, network or app is new to you.

## 3.4 DeFi in one page

Decentralised finance replaces the company in the middle with code running on a public blockchain. Trades, loans and positions are settled by smart contracts that anyone can inspect, and your funds stay under your keys until the moment you commit them. That transparency is the reason this book focuses on DeFi: you can see the order book, the open interest, the funding and even other traders' liquidation levels, all on-chain.

|  | Centralised exchange | DeFi protocol |
|---|---|---|
| Who holds the funds | The exchange | You, until you deposit into the protocol |
| Access | Account and identity checks | A wallet and an internet connection |
| Transparency | Internal books | Public, on-chain, verifiable |
| Main risks | Freezes, insolvency, hacks | Smart-contract bugs, fake sites, your own mistakes |
| Support | A help desk | Documentation and community; no one can reverse a transaction |

## 3.5 Hyperliquid: a quick introduction

Hyperliquid is a blockchain built for trading. Its core runs a fully on-chain order book for perpetual futures and spot markets, fast enough to feel like a centralised exchange, while every order, position and liquidation is recorded on-chain. A second layer, HyperEVM, runs ordinary smart contracts alongside it. Most of the trades in this book were made there.

- **Getting funds in:** deposit USDC from a supported network through the official app, or bridge it in. Your trading account is tied to your wallet address; there is no sign-up.
- **Trading:** perps on major coins and many smaller ones, with cross or isolated margin, all the order types from Chapter 2, and reduce-only stops and take-profits.
- **Funding:** settled every hour rather than every 8 hours. Check whether a rate is quoted per hour or per 8 hours before comparing it with other venues.
- **Transparency:** open interest, funding and large positions are public, which is why positioning data plays such a large part in Chapters 6 and 12.
- **Risks:** it is still a young system. Treat it like any DeFi protocol: size for the possibility of a bug, an outage or a sharp price spike on a thin market, and keep a stop well above your liquidation price.

Always reach Hyperliquid through its official address, saved as a bookmark, and confirm the site before connecting your wallet.

## 3.6 Ten traps to avoid on the way in

Most early losses come from a short list of avoidable mistakes, not from bad market calls. Each one has a simple guard.

| Trap | What happens | The guard |
|---|---|---|
| Fake sites and fake support | A look-alike link or a helpful stranger drains the wallet | Use bookmarks only; no real support team ever asks for a seed phrase |
| Seed phrase exposed | A photo, a cloud note or a typed phrase is stolen | Paper or metal, offline; signing on a separate device |
| Wrong network or address | Funds sent to a network the receiver does not support are lost or stuck | Match the network on both sides; send a small test first |
| Unlimited approvals | A contract you approved months ago empties the token | Approve only what you need; revoke old approvals |
| Leaving everything on an exchange | Withdrawals freeze or the exchange fails | Keep only trading money there; move the rest to self-custody |
| Too much leverage | A normal daily move liquidates the position | Start at 1–2×; know the liquidation price before entering (Chapter 2) |
| No stop, or a stop moved away | One trade wipes out weeks of gains | Stop placed with the entry, reduce-only, never widened (Chapter 22) |
| Chasing pumps and averaging down | Buying the top, then adding to a loser | Trade from a written setup; no adds to a losing trade (Section C) |
| Ignoring funding and fees | A position that goes nowhere still bleeds | Check funding before holding a perp for days (Chapter 27) |
| Revenge trading | Trying to win back a loss straight away, bigger | A daily loss limit (for example −2R or three losses), then stop for the day (Chapter 31) |

## 3.7 Tools used in this book

Two free web apps accompany this book, and the author uses both every day. They run in the browser on phone or desktop and are hosted on the permanent web (ar.io / Arweave). The next two pages introduce them; each app's own site has its latest manual and help.

## Wallet Inventario · [walletinvent.ar.io](https://walletinvent.ar.io)

**A multi-chain wallet and trading companion that keeps your keys away from the internet.** Wallet Inventario shows your Bitcoin, EVM and Solana addresses as one portfolio, and lets you send, swap, bridge and trade on Hyperliquid from the same screen. It never holds your keys: every transaction is signed elsewhere, by the companion Vault app on a separate device (by scanning QR codes), or by a hardware signer.

![Figure 3.1. Left: a portfolio view combining a Solana, a Base and a Bitcoin address. Right: the HyperEVM view with the HyperCore account (portfolio margin) showing an open ETH long, spot and lending balances, and the order buttons. Mock-ups in the app's style with sample figures, not a real account.](../images/mock_wallet.png)

*Figure 3.1. Left: a portfolio view combining a Solana, a Base and a Bitcoin address. Right: the HyperEVM view with the HyperCore account (portfolio margin) showing an open ETH long, spot and lending balances, and the order buttons. Mock-ups in the app's style with sample figures, not a real account.*

| Feature | What it gives you |
|---|---|
| Portfolio across chains | Bitcoin, EVM chains and Solana addresses in one view, watch-only |
| Signing kept separate | The Vault app on another device, Ledger, Keystone or the Inventario Hardware Signer |
| Swaps and bridges | Built-in swap and bridge modules, including moving USDC between chains |
| Hyperliquid trading | Perps and spot from the wallet, with stops and take-profits, using the official Hyperliquid interfaces |
| AI Suggest | A rule-based market read for the chart you are looking at: trend, levels, liquidation warnings and trade ideas at 1.5R or better |
| Verifiable releases | A signed static build that checks its own updates before using them |

How it fits this book: the onboarding path in this chapter ends in a wallet like this one, the execution rules of Chapter 17 map onto its order screens, and AI Suggest applies the trade-idea logic of Section C (entry, stop, target and R) to any market.

> Open it at [walletinvent.ar.io](https://walletinvent.ar.io). Start with a watch-only address and a small test transaction before moving real funds.

## Crypto Inventario · [cryptoinvent.ar.io](https://cryptoinvent.ar.io)

**A live price wall and charting tool for crypto markets.** Crypto Inventario fills your screen with live prices from Hyperliquid and many other exchanges, each with a mini chart. Tap any coin for a full chart with the indicators used throughout this book. Most of the chart screenshots in these pages were taken with it.

![Figure 3.2. The price wall on a green day, desktop (left) and phone (right): large tiles for BTC, ETH and SOL, ratio cards such as ETH/SOL and BTC/ETH, commodities, and small tiles, each edged green or red by its daily change. Mock-ups in the app's style with sample prices.](../images/mock_cryptoinvent_both.png)

*Figure 3.2. The price wall on a green day, desktop (left) and phone (right): large tiles for BTC, ETH and SOL, ratio cards such as ETH/SOL and BTC/ETH, commodities, and small tiles, each edged green or red by its daily change. Mock-ups in the app's style with sample prices.*

| Feature | What it gives you |
|---|---|
| Price wall | Hyperliquid perps by default, plus Binance, Coinbase, Bybit, OKX and other sources, with automatic failover |
| Full charts | Line or candles, MA20 and MA50, Bollinger bands, drawn lines and channels, and drag and pinch through time |
| Positioning data | Volume, open interest and funding under the price for perps |
| Compare and ratios | Overlay another coin, or build ratios such as ETH/BTC or ETH/SOL as their own cards |
| News and levels | A news panel per coin and a technical-analysis popup with levels and buy and sell ideas |
| Works like an app | Install it to the home screen; it runs from the device and updates itself only after verifying a signed release |

How it fits this book: Chapter 5 (structure), Chapter 6 (volume, open interest and funding) and Chapter 12 (BTC as the gate) all read straight off its charts. A simple daily setup is BTC, ETH and SOL on the wall, the 1H view for timing and the 1D view for context, with ETH/BTC as a ratio card.

> Open it at [cryptoinvent.ar.io](https://cryptoinvent.ar.io) and add it to your home screen for one-tap access.
