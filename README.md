# Awesome Crypto Arbitrage [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of crypto arbitrage scanners, perpetual funding rate screeners, market data APIs, MCP servers, open-source trading frameworks, public datasets, calculators, and quantitative risk research across CEX, DEX, perpetual DEX, and RWA markets.

Maintained by [Ace](https://github.com/ace-counts) ([X](https://x.com/ace_counts) · [Countroom](https://countroom.org)).  
Pull requests with high-signal tools, datasets, or empirical studies are welcome — no pay-to-play listings, no hype, no unverified yield claims.

## Contents

- [Arbitrage Scanners & Funding Rate Screeners](#arbitrage-scanners--funding-rate-screeners)
- [Market Data & Arbitrage APIs](#market-data--arbitrage-apis)
- [MCP Servers & AI Trading Agent Tools](#mcp-servers--ai-trading-agent-tools)
- [Python / TypeScript SDKs & Open-Source Frameworks](#python--typescript-sdks--open-source-frameworks)
- [Public Datasets & Research](#public-datasets--research)
- [Interactive Calculators](#interactive-calculators)
- [Core Arbitrage Mechanics & Risk Guides](#core-arbitrage-mechanics--risk-guides)
- [Contributing](#contributing)

---

## Arbitrage Scanners & Funding Rate Screeners

### Cross-Exchange Spread & Funding Scanners

- [Countroom](https://countroom.org/) — Live crypto arbitrage scanner and perpetual funding rate screener across 55+ CEX, DEX, perpetual DEX, and RWA/Pre-IPO venues in one table. Computes net spreads after verified taker fees on all four fills, walks order books for `$1k`/`$10k`/`$50k`, flags lookalike tickers and closed deposit/withdrawal networks, includes a 30-day carry backtester, Telegram/Pushover/web alerts, and The Club private trading desk (`$30/mo` Member; standalone API `$100/mo`; read-only, zero exchange trading keys, one-time crypto via Heleket).
- [Arbitrage Gap](https://arbitragegap.com/) — Net-of-fee spread scanner covering 45 exchanges (40 spot, 34 perpetual) with order-book depth sizing at your chosen amount, contract-address verification, and per-network transfer status (`$49`–`$299/mo`, delayed free tier).
- [ArbiHunt](https://arbihunt.com/) — Budget-friendly cross-exchange spot and triangular scanner across 29 exchanges that deducts both taker fees and cheapest open withdrawal network fees (`$19.99/mo` PRO, free tier for spreads under 2%).
- [ArbitrageScanner](https://arbitragescanner.io/) — Broad multi-tool suite covering 40+ CEX and DEX venues with spot spreads (`$99/mo` Start), perpetuals/funding (`$195/mo` Business), dedicated DEX tool (`$397/mo` Platinum), plus wallet analysis and message monitoring.
- [SpreadScan](https://spreadscan.com/) — Cross-exchange, CEX–DEX, triangular, funding, and P2P scanner across 21 connected exchanges (`$15` P2P / `$25` Market Scanner / `$36` Premium).
- [VoltArb](https://www.voltarb.com/) — CEX–DEX and DEX–DEX spread scanner across ~30 venues with Telegram Mini App and a separate net-profit tracker (`$29/mo`, 60-second delayed free tier).
- [Arbi.TEAM](https://arbi.team/) — Cross-exchange spread scanner across 38 exchanges with deal-amount filtering, transfer status checks, and sound alerts (`$30/30d`).
- [ArbiScreen](https://arbiscreen.com/) — Web scanner covering 11 global and 6 regional exchanges (including Luno, VALR, BtcTurk, and WazirX) with spot, futures, and funding (`Pro 65/mo`, `$149/mo` Premium, 5-pair free tier).
- [P2P Army](https://p2p.army/en) — Combined P2P, CEX, DEX, and perpetual funding scanner covering 35+ exchanges, 9 P2P markets, and 28 futures venues (`$199/mo` DEX/CEX/Futures).

### Dedicated Perpetual Funding Screeners

- [Countroom Live Funding](https://countroom.org/funding-rates) — Free public funding rate tables normalized to APR across 1h, 4h, and 8h venues, with settled 24h/7d history for flagship markets ([BTC](https://countroom.org/funding-rates/BTC), [ETH](https://countroom.org/funding-rates/ETH), [SOL](https://countroom.org/funding-rates/SOL)).
- [arb.sh](https://arb.sh/funding/arbitrage) — Public funding arbitrage screener covering 63 CEX and perp DEX venues with Paid 7d and Net 7d rankings after estimated taker fees and slippage.
- [Sharpe](https://www.sharpe.ai/products/funding-rates) — Free derivatives terminal covering funding across 35 CEX and perp DEX venues, dated-futures basis, calendar spreads, borrow rates, and net-APR arbitrage boards.
- [FundingView](https://fundingview.app/) — Delta-neutral perpetual funding screener and backtester focused on perp DEXs (16 perp DEXs free; 11 CEXs and `$500k`–`$1M` order-book slippage on `$21.11/mo` Premium).
- [Loris Tools](https://loris.tools/funding/arbitrage) — Perpetual funding scanner and historical backtester covering 43+ venues (heavy perp DEX coverage) with 8h-normalized basis points.
- [CoinGlass Funding Arbitrage](https://www.coinglass.com/FrArbitrage) — Widely used free cross-exchange funding rate, heatmap, and spot-perp table (gross APR before trading fees).
- [Orbit](https://orbitperpdex.com/screener) — Public CEX and perp DEX funding screener with an integrated historical settlement pair backtester.
- [ArtemonTools](https://artemontools.com/en/funding) — Public funding screener pairing predicted spreads with 24h, 7d, and 30d realized funding windows.
- [Yieldo](https://yieldo.me/arbitrage/funding) — Public funding arbitrage table comparing annualized same-time hourly rates across CEX and perp DEX pairs.
- [Funding Rates](https://fundingrates.app/funding-rate-arbitrage/) — Lightweight public tracker displaying the widest gross cross-venue funding gap per asset.

---

## Market Data & Arbitrage APIs

- [Countroom Market Data & Arbitrage API](https://countroom.org/api) — Standalone read-only REST + WebSocket arbitrage and funding API across 55+ CEX, DEX, and RWA venues (`$100/mo`, zero exchange keys). Includes 27 REST endpoints (`GET`/`HEAD`) + 2 concurrent `wss://countroom.org/api/v2/ws` ranked delta streams (up to 500 rows), `5 req/s` REST, `1 req/s` history, `8 GiB/day`, `3 IP subnets/30m`, exact venue decimal strings (never `float64`), strict `null`-with-reason provenance, and zero-key public endpoints (`/api/v1/venues`, `/api/v1/preview`, `/api/v1/status`).
  - [OpenAPI 3.1 Specification (`openapi.json`)](https://countroom.org/openapi.json) — Machine-readable schema for all 27 REST routes, data contracts, and error codes.
  - [LLM & Coding Agent Integration Spec (`llms-api.txt`)](https://countroom.org/llms-api.txt) — Complete protocol guide for coding agents, including `/api/v2/ws` state-machine rules and invariant checklists.
- [CoinGlass API](https://docs.coinglass.com/reference/fr-arbitrage) — Derivatives analytics REST API including the `/fr-arbitrage` funding arbitrage endpoint for same-interval contracts (starts at Startup `$95/mo` or `$948/yr`; returns gross APR and maker fee rates separately).
- [Sharpe API](https://www.sharpe.ai/pricing) — REST API and MCP feed for derivatives funding, dated-futures basis, open interest, and borrow rates across 35 venues (`$29`–`$149/mo`, 7-day / 250-request trial).
- [Loris Tools API](https://loris.tools/pricing) — Perpetual futures data API covering 43 venues (32 DEXs) with historical funding depth (free BTC/ETH key; Dev `$79/mo`, Pro `$199/mo`, Team `$499/mo`).
- [CCXT](https://github.com/ccxt/ccxt) — Unified open-source library wrapping public and private REST/WebSocket APIs across 100+ centralized and decentralized exchanges for direct execution and venue integration.
- [CCXT Pro](https://docs.ccxt.com/#/ccxt.pro.manual) — Unified exchange WebSocket streaming interface built into CCXT for direct low-latency order-book and trade feeds.
- [Tardis.dev](https://tardis.dev/) — Tick-level historical order-book, trade, and derivative market-data replay API for quantitative backtesting across major crypto exchanges.

---

## MCP Servers & AI Trading Agent Tools

- [`@countroom/mcp-server`](https://github.com/ace-counts/countroom-mcp) — Official read-only Model Context Protocol (MCP) server for Countroom. Lets Claude, Cursor, Windsurf, and autonomous research agents query live cross-venue net spreads, order-book sizing, funding rates, 30-day funding stats, margin borrow pools, deposit/withdrawal network status, and trap flags across 55+ venues — with zero trading keys.
- [Countroom `llms.txt`](https://countroom.org/llms.txt) & [`llms-api.txt`](https://countroom.org/llms-api.txt) — Structured machine-readable documentation engineered for LLM retrieval and zero-hallucination code generation.
- [Sharpe MCP](https://www.sharpe.ai/pricing) — MCP integration exposing Sharpe's derivatives funding, basis, and borrow tables to Claude, Cursor, and ChatGPT (`$29/mo+`).
- [Model Context Protocol Specification](https://modelcontextprotocol.io/) — Open protocol standard for connecting AI assistants and agent loops to live market-data sources and deterministic tools.
- [SwapRoute MCP](https://github.com/BotShelfVampire/swaproute-mcp) — Non-custodial swap MCP server and CLI for AI agents and bots. Returns live swap quotes and unsigned transactions that the caller's own wallet signs. Same-chain quotes via KyberSwap or ParaSwap carry only the 0.25% SwapRoute fee; LI.FI routes add LI.FI's own 0.25%. Fee breakdown: [fees.json](https://botshelfvampire.com/fees.json).

---

## Python / TypeScript SDKs & Open-Source Frameworks

- [`countroom-python`](https://github.com/ace-counts/countroom-python) — Official typed Python SDK for the Countroom Market Data & Arbitrage API. Preserves exact `Decimal` strings on prices/sizes/rates, enforces strict `None` provenance, supports `ETag`/`304` conditional caching, and implements the stateful `/api/v2/ws` delta client with sequence-gap recovery.
- [CCXT](https://github.com/ccxt/ccxt) — JavaScript, TypeScript, Python, PHP, C#, and Go library for connecting directly to exchange order books and execution endpoints (pair a cross-venue discovery feed like Countroom API with direct exchange sockets for execution).
- [Hummingbot](https://github.com/hummingbot/hummingbot) — Open-source Python/Cython framework for running market-making, cross-exchange arbitrage, and funding-rate capture strategies across CEX and DEX venues.
- [Freqtrade](https://github.com/freqtrade/freqtrade) — Open-source Python crypto trading bot framework with backtesting, dry-run simulation, Telegram control, and CCXT venue support.
- [NautilusTrader](https://github.com/nautechsystems/nautilus_trader) — High-performance Rust-core / Python-API algorithmic trading and event-driven backtesting platform suited for multi-venue crypto strategies.

---

## Public Datasets & Research

- [Funding Rates Across 43 Exchanges (374-Hour Study & CSV Dataset)](https://countroom.org/articles/funding-rates-across-exchanges) — Hourly predicted funding APR and settlement intervals for BTC, ETH, and SOL across 43 CEX and perp DEX venues (6–22 Nov 2026). Key findings: major CEXs averaged `3.10%`–`5.68%` APR on BTC vs `7.64%` median across 43 venues; 15 of 43 venues sat near the `10.95%` default rate; fastest fee-repaying large-venue pair was Short Lighter / Long OKX (`6.82 pt` mean BTC gap, `~5.3 days` to repay `0.10%` round-trip taker fees) vs Hyperliquid / Binance (`2.89 pts`, `~24 days`).
- [25,880 Cross-Exchange Spreads: Order-Book Depth & Stale Quote Study](https://countroom.org/articles/crypto-spread-depth-stale-quotes) — Empirical snapshot of 25,880 routes with `>= 0.2%` gross entry spread: `63%` held under `$100` at top of book, `23%` had a stale quote on one leg, and only `2,035` routes (`~8%`) passed basic tradability filters.
- [2,268 Spreads Over 1%: Five-Step Attrition Funnel](https://countroom.org/articles/arbitrage-profit-after-fees-slippage) — Breakdown showing how `2,268` routes over `1%` gross narrowed to `1,360` clean routes, `1,007` net-positive after 4 taker fees (median round-trip taker cost `0.31%`), `144` with `$1,000` depth within `0.5%`, and `26` at `$10,000`.
- [46 Sourced Crypto Exchange Profiles](https://countroom.org/crypto-exchanges) — Structured dossier covering KYC limits, restricted jurisdictions, custody model, security incidents, and withdrawal halts across 46 CEX and perp DEX venues.
- [Perp DEX Trading Fees Compared (29 Venues)](https://countroom.org/articles/perp-dex-fees-compared) — Base-tier maker and taker fee matrix across 29 perpetual DEXs (Hyperliquid, Lighter, Paradex, edgeX, GRVT, Aster, Extended, and more), each sourced to official fee docs.
- [Crypto Exchange Trading Fees Compared (Spot & Perps)](https://countroom.org/articles/crypto-exchange-fees-compared) — Base-tier spot and perpetual fee table across 14 exchanges with four-fill round-trip cost arithmetic.
- [BTC Funding During the Dec 4–5 Sell-Off](https://countroom.org/articles/btc-funding-dec-2026-selloff) — Minute-level breakdown of how Binance, Bybit, OKX, and Hyperliquid BTC funding diverged during a `12.16%` 24-hour drawdown.
- [Proof of Reserves Compared (11 Exchanges)](https://countroom.org/articles/proof-of-reserves-compared) — Audit cadence, methodology, and verification blind spots across Binance, OKX, Bybit, Bitget, Gate, MEXC, Kraken, and peers.

---

## Interactive Calculators

- [Countroom Round-Trip Arbitrage Profit Calculator](https://countroom.org/articles/arbitrage-profit-after-fees-slippage) — Calculates real round-trip arbitrage profit after taker fees and slippage across all four fills, entry/exit gaps, trade size, and holding costs.
- [Countroom Funding Arbitrage Break-Even Calculator](https://countroom.org/articles/funding-arbitrage-break-even) — Computes exact break-even days required for a net funding APR spread to pay back four round-trip taker fees and entry spread costs.
- [Yieldo Funding Arbitrage Execution Calculator](https://yieldo.me/tools/funding-arbitrage-calculator) — Estimates funding carry net of taker fees and user-specified execution budgets.
- [ArtemonTools Funding Break-Even Tools](https://artemontools.com/en/tools) — Quick break-even estimators for cross-venue funding rate pairs.

---

## Core Arbitrage Mechanics & Risk Guides

### Spread & Trap Mechanics

- [Crypto Arbitrage: Why Most Spreads Aren't Tradable](https://countroom.org/guides/crypto-arbitrage) — Complete field manual covering order-book walking, four-fill fee math, transfer traps, and stale quotes.
- [Crypto Spread Arbitrage, Step by Step: Transfer vs Converge](https://countroom.org/articles/crypto-spread-arbitrage-step-by-step) — Inventory-on-both-sides, hedged transfer, and convergence execution workflows compared.
- [Same Ticker, Different Coin: How to Check Before You Hedge](https://countroom.org/articles/same-ticker-different-coin) — Case study of a `+5.7%` "AI" spread between Binance (Sleepless AI) and OKX (Gensyn), plus the five-step contract and index check.
- [Why a Coin Costs 21% More on One Exchange: Closed Deposits](https://countroom.org/articles/exchange-premium-closed-deposits) — Forensic analysis of LIT trading `+21%` on KuCoin and `+17.4%` on Gate while deposits were closed, and CC trading up to `-12.3%` below market on MEXC with withdrawals halted.
- [Moving USDT Between Exchanges: Networks, Fees & Times](https://countroom.org/articles/usdt-transfer-networks-fees) — Per-network USDT withdrawal fees, minimums, and confirmation risks across seven major exchanges.

### Perpetual Funding, Perp DEX & Venue Risks

- [Funding Rate Arbitrage and the Costs That Set Break-Even](https://countroom.org/guides/funding-rate-arbitrage) — End-to-end guide to delta-neutral carry, cross-interval APR normalization, and fee payback horizons.
- [Funding Rate to APR: Comparing 1h, 4h, and 8h Exchanges](https://countroom.org/articles/funding-rate-to-apr) — Why `0.01%` hourly is `8x` larger than `0.01%` every 8 hours, and why interval must be read per market rather than per exchange.
- [Funding Rate Rules by Exchange: Intervals, Caps & Formulas](https://countroom.org/articles/funding-rate-rules-by-exchange) — Side-by-side breakdown of Binance, Bybit, OKX, Hyperliquid, Lighter, and Aster formulas, clamps, and dynamic interval switching.
- [Funding Rate Caps Explained](https://countroom.org/articles/funding-rate-cap) — How exchange funding caps distort predicted APR vs actual basis when perps trade far away from spot.
- [Perp DEX vs Centralized Exchange for Arbitrage](https://countroom.org/articles/perp-dex-vs-cex-arbitrage) — Custody, latency, fees, oracle pricing, liquidation, and bridge tradeoffs when hedging one leg on Hyperliquid, Lighter, or dYdX against Binance or Bybit.
- [Auto-Deleveraging (ADL): How It Breaks a Hedged Position](https://countroom.org/articles/auto-deleveraging-hedged-positions) — Why profitable short/long hedges get forcefully unwound on Hyperliquid, Lighter, and GMX during extreme volatility.
- [Pre-IPO Perpetuals Explained](https://countroom.org/articles/pre-ipo-perpetuals-explained) — Unit conventions, oracle marks, rebases, and IPO settlement mechanics across pre-IPO perpetual venues.
- [Delistings and Arbitrage: How Perps Settle](https://countroom.org/articles/delisting-arbitrage-risks) — Final settlement rules and asymmetric basis risk when one venue delists a hedged asset.
- [When Exchanges Halted Withdrawals: Five Real Cases](https://countroom.org/articles/exchange-withdrawal-halts) & [Perp DEX Outages & Price Glitches](https://countroom.org/articles/perp-dex-outages-price-glitches) — Real operational failure modes every multi-venue trader and bot builder needs in their risk model.
- [Can an Exchange Freeze You for Arbitrage?](https://countroom.org/articles/exchange-account-freezes-arbitrage) — Terms-of-service clauses and behavioral triggers across centralized exchanges.

---

## Contributing

Found a genuinely useful arbitrage scanner, open-source SDK, MCP server, public dataset, or quantitative post-mortem?

1. Open a Pull Request adding one concise, factual line in alphabetical order under the relevant section.
2. Include only verifiable facts (pricing, exchange count, or methodology linked to primary documentation). No affiliate links, referral codes, or promotional superlatives.
3. Questions or dataset tips: `ace@countroom.org` · [X (@ace_counts)](https://x.com/ace_counts) · [Telegram](https://t.me/countroom_org).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work under [CC0 1.0 Universal](LICENSE).
