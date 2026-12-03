# CabalSpy — Solana KOL API, KOL Wallet Tracker & Smart Money API

**The real-time multi-chain data layer for labeled wallets: KOLs, Smart Money and Whales on Solana, BNB Chain, Base, Ethereum, Robinhood Chain and Elysium.**

CabalSpy is a **Solana KOL API** and **Smart Money API** for trading terminals, copy-trading apps, analysts and AI agents. We track **6,000+ labeled wallets** — **2,900+ KOL wallets** linked to their X (Twitter) profiles, **3,000+ Smart Money wallets** picked by on-chain track record, and Solana Whales. 30+ REST endpoints and 6 WebSocket streams deliver every trade, holding and PnL change the moment a tracked wallet moves — no polling.

## Solana KOL API in one request

Every KOL wallet on Solana with name, X profile and picture, plus live trades, PnL and holdings — one REST call or one WebSocket stream:

```bash
curl "https://api.cabalspy.xyz/v1/wallets?blockchain=solana&type=kol&api_key=YOUR_KEY"
```

Free API key: [apidashboard.cabalspy.xyz](https://apidashboard.cabalspy.xyz/register) · Overview: [**kol-api**](https://github.com/CabalSpy/kol-api) · Guide: [Solana KOL API](https://www.cabalspy.xyz/solana-kol-api/) · SDKs for [TypeScript](https://github.com/CabalSpy/cabalspy-js), [Python](https://github.com/CabalSpy/cabalspy-python) and [Rust](https://github.com/CabalSpy/cabalspy-rust).

## Coverage

| Chain | KOL wallets | Smart Money wallets | Whales |
|---|---|---|---|
| Solana | 1,200+ | 1,000+ | ✓ |
| BNB Chain | 1,700+ | 600+ | — |
| Base | 1,700+ | 100+ | — |
| Ethereum | 1,700+ | 700+ | — |
| Robinhood Chain | 1,700+ | 650+ | — |
| Elysium | 1,700+ | 50+ | — |

*As of December 2026. Every KOL wallet carries a name, X profile and picture.*

## Integrations

**Official SDKs** — full v1 REST and WebSocket coverage
- TypeScript / JavaScript — [`cabalspy`](https://www.npmjs.com/package/cabalspy) · [cabalspy-js](https://github.com/CabalSpy/cabalspy-js)
- Python — [`cabalspy`](https://pypi.org/project/cabalspy/) · [cabalspy-python](https://github.com/CabalSpy/cabalspy-python)
- Rust — [`cabalspy`](https://crates.io/crates/cabalspy) · [cabalspy-rust](https://github.com/CabalSpy/cabalspy-rust)

**AI agents**
- [CabalSpy MCP Server](https://github.com/CabalSpy/CabalSpy-MCP-Server) — KOL, Smart Money and Whale data as MCP tools for Claude, Cursor and any MCP client. Listed on Smithery and Glama.
- x402 pay-per-request — AI agents pay in USDC, no account or API key: [`cabalspy-x402`](https://github.com/CabalSpy/cabalspy-x402) (TypeScript) · [`cabalspy-x402`](https://github.com/CabalSpy/cabalspy-x402-python) (Python)

**CabalSpy ID — SocialFi layer**
- Login with X plus verified wallets, live trades and PnL of your users, token theses, leaderboards and copy trading.
- SDKs: [cabalspy-id-js](https://github.com/CabalSpy/cabalspy-id-js) · [cabalspy-id-python](https://github.com/CabalSpy/cabalspy-id-python) · [socialfi-api](https://github.com/CabalSpy/socialfi-api) · [socialfi-thesis](https://github.com/CabalSpy/socialfi-thesis) · [socialfi-widget](https://github.com/CabalSpy/socialfi-widget)

**Products**
- **Calls** — curated token calls via REST and WebSocket.
- **Trading Terminal** — [app.cabalspy.xyz](https://app.cabalspy.xyz/)
- **Leaderboard** — [leaderboard.cabalspy.xyz](https://leaderboard.cabalspy.xyz/) for KOL and Smart Money PnL rankings.
- **Widget** — embeddable live wallet bubble map, one iframe.
- **AlphaBot** — AI call bot surfacing high-signal token calls from real-time KOL activity.
- **Chrome Extension** — see which KOL and Smart Money wallets hold any token, how much, and their win rate.

**Examples**
- [Leaderboard-Demo](https://github.com/CabalSpy/Leaderboard-Demo) · [Wallet-Tracker-Demo](https://github.com/CabalSpy/Wallet-Tracker-Demo) · [kol-realtime-holder-table](https://github.com/CabalSpy/kol-realtime-holder-table) · [kol-tradingview-integration](https://github.com/CabalSpy/kol-tradingview-integration)

## Use cases

- **Wallet Tracking** — full trader profile: stats, realized PnL, live holdings and a PnL calendar for any tracked wallet. *(all chains)*
- **Leaderboard** — rank KOL, Smart Money and Whale wallets by PnL, win rate, trades or volume. *(all chains)*
- **Wallet Count** — live badge showing how many KOL and Smart Money wallets are in a token right now. *(all chains)*
- **Chart Events** — live buy/sell bubbles on a price chart the moment a KOL trades. *(all chains)*
- **Supply Holding** — real-time share of token supply held by tracked wallets. *(all chains)*
- **Signal Service** — cluster detection and live entry/exit alerts when several KOL or Smart Money wallets buy together. *(all chains)*
- **Real-Time Holding Table** — live holder table merging position, native balance and bundle flags. *(Solana)*
- **KOL Bundle Detection** — coordinated KOL and side-wallet buys with a confidence score. *(Solana)*
- **PnL Calendar** — day-by-day realized PnL, win and loss streaks at a glance. *(all chains)*

## Who uses it

CabalSpy's KOL API and Smart Money API power [Axiom Exchange](https://x.com/AxiomExchange), [Trade Genius](https://tradegenius.com/), [o1 Exchange](https://x.com/o1_exchange), [Trojan on Solana](https://x.com/TrojanOnSolana) and [Glyde](https://x.com/GlydeGG), among others.

## Links

- 🌐 [cabalspy.xyz](https://www.cabalspy.xyz/) — [KOL API](https://www.cabalspy.xyz/kol-api/) · [Smart Money API](https://www.cabalspy.xyz/smart-money-api/) · [Solana KOL API](https://www.cabalspy.xyz/solana-kol-api/) · [SDKs](https://www.cabalspy.xyz/sdks/) · [MCP](https://www.cabalspy.xyz/mcp/) · [Pricing](https://www.cabalspy.xyz/pricing/)
- 📖 [Documentation](https://docs.cabalspy.xyz/) · [Changelog](https://docs.cabalspy.xyz/changelog)
- 🔑 [API Dashboard — start for free](https://apidashboard.cabalspy.xyz/register)
- 🐦 [@CabalSpySol](https://x.com/CabalSpySol)
- 💬 [Discord](https://discord.gg/YgTPeZ2UYc)
- 📲 [Telegram](https://t.me/CabalSpyPortal)
