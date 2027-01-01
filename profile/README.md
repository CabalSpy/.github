# CabalSpy: The Labeled Wallet API for KOLs, Smart Money, Whales, Deployers, Snipers & Insiders

**See who is behind every trade, in real time, on Solana, BNB Chain, Base, Ethereum, Robinhood Chain and Elysium.** For trading terminals, copy trading apps, bots, analysts and AI agents.

| Data | What you get | Chains |
|---|---|---|
| **[KOL API](https://www.cabalspy.xyz/kol-api/)** | 3,400+ KOL wallets with name, picture and X profile: live trades, holdings, PnL, win rate, leaderboards | all 6 |
| **[Smart Money API](https://www.cabalspy.xyz/smart-money-api/)** | 3,200+ smart money wallets, picked by their on-chain track record, with the same data | all 6 |
| **Whale wallets** | 25+ whales with trades, holdings and PnL | Solana |
| **[Token Deployer API](https://www.cabalspy.xyz/deployer-api/)** | The dev behind any token: 546,000+ deployer wallets and 3.3M+ launches with tier, bond rate, rug ratio, linked wallets, dev sells and almost bonded tokens | all except Elysium |
| **[Sniper API](https://www.cabalspy.xyz/sniper-api/)** | 37,000+ sniper wallets that buy within 3 seconds of a token's first trade: PnL, win rate, entry speed, hold time, and the first buyers of any token | all except Elysium |
| **[Insider API](https://www.cabalspy.xyz/insider-api/)** | How many insiders hold a token and how much of the supply they own | all 6 (supply share: not Elysium) |
| **Token data** | Holders, trades, buy pressure, price and market cap of any token that tracked wallets trade | all 6 |
| **[Signals](https://www.cabalspy.xyz/use-cases/kol-signals/)** | Cluster buys, entries and exits of KOL and smart money wallets | all 6 |
| **[Bundle detection](https://www.cabalspy.xyz/use-cases/kol-bundle-detection/)** | KOLs that buy together with hidden side wallets | Solana |
| **[Crypto Calls API](https://www.cabalspy.xyz/calls-api/)** | Curated token calls with measured 24-hour performance | Solana, BNB Chain, Ethereum, Robinhood Chain |
| **Live data** | 9 WebSocket streams and signed webhooks for launches, bonds, rugs and the trades of a sniper wallet | see [docs](https://docs.cabalspy.xyz/get-started) |
| **[CabalSpy ID](https://www.cabalspy.xyz/cabalspy-id/)** | The SocialFi layer: login with X, verified wallets, live trades of your users, theses, copy trading, competitions | all 6 |

Tier and bond rate exist on Solana, BNB Chain and Robinhood Chain, almost bonded tokens too. Snipers are tracked since December 29, 2026.

40+ REST endpoints, SDKs for TypeScript, Python and Rust, an [MCP server](https://github.com/CabalSpy/CabalSpy-MCP-Server) with 62 tools and [x402](https://www.cabalspy.xyz/x402/) pay per request. Free plan, no credit card.

## Solana KOL API in one request

Every KOL wallet on Solana with name, X profile and picture, plus live trades, PnL and holdings — one REST call or one WebSocket stream:

```bash
curl "https://api.cabalspy.xyz/v1/wallets?blockchain=solana&type=kol&api_key=YOUR_KEY"
```

Free API key: [apidashboard.cabalspy.xyz](https://apidashboard.cabalspy.xyz/register) · Overview: [**kol-api**](https://github.com/CabalSpy/kol-api) · Guide: [Solana KOL API](https://www.cabalspy.xyz/solana-kol-api/) · SDKs for [TypeScript](https://github.com/CabalSpy/cabalspy-js), [Python](https://github.com/CabalSpy/cabalspy-python) and [Rust](https://github.com/CabalSpy/cabalspy-rust).

Who launched a token, and how did their other launches end?

```bash
curl "https://api.cabalspy.xyz/v1/tokens/deployer?blockchain=solana&mint=MINT_ADDRESS&api_key=YOUR_KEY"
```

## Coverage

| Chain | KOL wallets | Smart money wallets | Whales | Token deployers | Snipers |
|---|---|---|---|---|---|
| Solana | 1,300+ | 1,000+ | 25+ | 285,000+ | 32,000+ |
| BNB Chain | 2,100+ | 600+ | — | 60,000+ | 3,800+ |
| Base | 2,100+ | 110+ | — | 177,000+ | 200+ |
| Ethereum | 2,100+ | 700+ | — | 4,900+ | 350+ |
| Robinhood Chain | 2,100+ | 650+ | — | 19,000+ | 600+ |
| Elysium | 2,100+ | 50+ | — | — | — |

*As of January 2027. A dev or sniper who is active on several chains counts once in the 546,000+ and 37,000+. Live numbers: [cabalspy.xyz](https://www.cabalspy.xyz/).*

## Integrations

**Official SDKs** — REST in all three, WebSocket streams in TypeScript and Python
- TypeScript / JavaScript — [`cabalspy`](https://www.npmjs.com/package/cabalspy) · [cabalspy-js](https://github.com/CabalSpy/cabalspy-js)
- Python — [`cabalspy`](https://pypi.org/project/cabalspy/) · [cabalspy-python](https://github.com/CabalSpy/cabalspy-python)
- Rust — [`cabalspy`](https://crates.io/crates/cabalspy) · [cabalspy-rust](https://github.com/CabalSpy/cabalspy-rust)

**AI agents**
- [CabalSpy MCP Server](https://github.com/CabalSpy/CabalSpy-MCP-Server) — 62 read-only tools for Claude, Cursor and any MCP client: KOL, Smart Money and Whale wallets, token deployers, snipers, signals, calls and CabalSpy ID. Listed on Glama.
- x402 pay-per-request — AI agents pay in USDC, no account or API key: [`cabalspy-x402`](https://github.com/CabalSpy/cabalspy-x402) (TypeScript) · [`cabalspy-x402`](https://github.com/CabalSpy/cabalspy-x402-python) (Python)

**CabalSpy ID — SocialFi layer**
- Login with X, Telegram or Google plus verified wallets, live trades and PnL of your users, token theses, Trade Feed, leaderboards, copy trading, competitions, callouts (on request) and white-label.
- SDKs: [cabalspy-id-js](https://github.com/CabalSpy/cabalspy-id-js) · [cabalspy-id-python](https://github.com/CabalSpy/cabalspy-id-python) · [socialfi-api](https://github.com/CabalSpy/socialfi-api) · [socialfi-thesis](https://github.com/CabalSpy/socialfi-thesis) · [socialfi-widget](https://github.com/CabalSpy/socialfi-widget)

**Products**
- **Deployer API** — the dev behind any token: launches, tier, bond rate, rugs, linked wallets, almost bonded tokens. [Docs](https://docs.cabalspy.xyz/deployer-profile)
- **Sniper API** — sniper wallets with PnL, win rate and entry speed, the snipers and first buyers of any token, live stream and webhooks. [Docs](https://docs.cabalspy.xyz/sniper-leaderboard)
- **Deployer webhooks** — launches, migrations, almost bonded tokens and rugs pushed to your server. [Docs](https://docs.cabalspy.xyz/webhooks)
- **Calls** — curated token calls with measured hit rates via REST and WebSocket. [Docs](https://docs.cabalspy.xyz/calls)
- **Trading Terminal and Telegram bot** — [app.cabalspy.xyz](https://app.cabalspy.xyz/) · [@CabalSpy_Signal_bot](https://t.me/CabalSpy_Signal_bot)
- **Leaderboard** — [leaderboard.cabalspy.xyz](https://leaderboard.cabalspy.xyz/) for KOL, Smart Money, Whale, token deployer and sniper rankings.
- **KOL widget** — embeddable live wallet bubble map, one iframe.
- **Deployer widget** — every token a dev launched, on your site. [Free](https://docs.cabalspy.xyz/deployer-widget)
- **AlphaBot** — AI call bot surfacing high-signal token calls from real-time KOL activity.
- **Chrome Extension** — see which KOL and Smart Money wallets hold any token, how much, and their win rate.

**Examples**
- [Leaderboard-Demo](https://github.com/CabalSpy/Leaderboard-Demo) · [Wallet-Tracker-Demo](https://github.com/CabalSpy/Wallet-Tracker-Demo) · [kol-realtime-holder-table](https://github.com/CabalSpy/kol-realtime-holder-table) · [kol-tradingview-integration](https://github.com/CabalSpy/kol-tradingview-integration)

## Use cases

- **Dev Check** — see who launched a token, their other launches and rugs before you buy. *(all chains except Elysium)*
- **Sniper Check** — every sniper of a token, the supply they took and what they still hold. *(all chains except Elysium)*
- **Insider Check** — how many insiders hold a token. *(all chains)*
- **Launch and Rug Alerts** — a webhook or stream event when a dev launches, a token bonds or rugs. *(all chains except Elysium)*
- **Almost Bonded** — tokens close to completing their curve. *(Solana, BNB Chain, Robinhood Chain)*
- **Wallet Tracking** — full trader profile: stats, realized PnL, live holdings and a PnL calendar for any tracked wallet. *(all chains)*
- **Leaderboard** — rank KOL, Smart Money and Whale wallets with PnL, win rate, trades and volume. *(all chains)*
- **Wallet Count** — live badge showing how many KOL wallets are in a token right now. *(all chains)*
- **Chart Events** — live buy/sell bubbles on a price chart the moment a KOL trades. *(all chains)*
- **Supply Holding** — real-time share of token supply held by tracked wallets. *(all chains)*
- **Signal Service** — cluster detection and live entry/exit alerts when several KOL or Smart Money wallets buy together. *(all chains)*
- **Real-Time Holding Table** — live holder table merging position, native balance and bundle flags. *(all chains, bundle flags on Solana)*
- **KOL Bundle Detection** — coordinated KOL and side-wallet buys with a confidence score. *(Solana)*
- **PnL Calendar** — day-by-day realized PnL, win and loss streaks at a glance. *(all chains)*

## Who uses it

CabalSpy data runs at [Axiom Exchange](https://x.com/AxiomExchange), [Genius Terminal](https://tradegenius.com/), [o1 Exchange](https://x.com/o1_exchange), [Trojan on Solana](https://x.com/TrojanOnSolana) and [Glyde](https://x.com/GlydeGG), among others.

## Links

- 🌐 [cabalspy.xyz](https://www.cabalspy.xyz/) — [KOL API](https://www.cabalspy.xyz/kol-api/) · [Smart Money API](https://www.cabalspy.xyz/smart-money-api/) · [Solana KOL API](https://www.cabalspy.xyz/solana-kol-api/) · [Deployer API](https://www.cabalspy.xyz/deployer-api/) · [Sniper API](https://www.cabalspy.xyz/sniper-api/) · [Insider API](https://www.cabalspy.xyz/insider-api/) · [Calls API](https://www.cabalspy.xyz/calls-api/) · [CabalSpy ID](https://www.cabalspy.xyz/cabalspy-id/) · [SDKs](https://www.cabalspy.xyz/sdks/) · [MCP](https://www.cabalspy.xyz/mcp/) · [Pricing](https://www.cabalspy.xyz/pricing/)
- 📖 [Documentation](https://docs.cabalspy.xyz/) · [Changelog](https://docs.cabalspy.xyz/changelog)
- 🔑 [API Dashboard — start for free](https://apidashboard.cabalspy.xyz/register)
- 🐦 [@CabalSpySol](https://x.com/CabalSpySol)
- 💬 [Discord](https://discord.gg/YgTPeZ2UYc)
- 📲 [Telegram](https://t.me/CabalSpyPortal)
