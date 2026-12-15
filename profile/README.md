# PositionBar

**Every position. One place.**

[PositionBar](https://positionbar.com) is a free, strictly read-only native **macOS 26+ menu bar portfolio tracker** that unifies **16 exchanges, stock brokers, prediction markets, and multi-chain Web3 wallets** in one glanceable panel—with local **Apple Keychain** storage, optional end-to-end encrypted **iCloud Keychain** sync, native macOS widgets, and a built-in **local OAuth 2.1 MCP server (14 tools)** for Claude, Cursor, and Codex.

## Install (macOS 26+)

```sh
brew install --cask positionbar/tap/positionbar
```

Or download the notarized Universal DMG directly from [positionbar.com/download](https://positionbar.com/download) or [PositionBar/releases](https://github.com/PositionBar/releases/releases).

## 16 Supported Platforms

| Category | Platforms | Connection |
| --- | --- | --- |
| **Crypto Exchanges** | [OKX](https://positionbar.com/platforms/okx), [Binance](https://positionbar.com/platforms/binance), [Bybit](https://positionbar.com/platforms/bybit), [Bitget](https://positionbar.com/platforms/bitget), [Coinbase](https://positionbar.com/platforms/coinbase), [Gate](https://positionbar.com/platforms/gate) | Browser OAuth (OKX) or Read-Only API key |
| **On-Chain & Prediction Markets** | [Web3 Wallet](https://positionbar.com/platforms/web3wallet) (15 EVM + Solana, Sui, TRON, TON), [Hyperliquid](https://positionbar.com/platforms/hyperliquid) (Native + HIP-3, staking, vaults), [Polymarket](https://positionbar.com/platforms/polymarket) (open, redeemable & Combos), [Predict.fun](https://positionbar.com/platforms/predictfun), [GMGN](https://positionbar.com/platforms/gmgn) (11 chains) | Public address (no signing) or Read-Only API key |
| **Stock Brokers** | [Futu](https://positionbar.com/platforms/futu) (no OpenD), [moomoo](https://positionbar.com/platforms/moomoo) (no OpenD), [Longbridge](https://positionbar.com/platforms/longbridge), [Tiger Brokers](https://positionbar.com/platforms/tiger), [Tonghuashun](https://positionbar.com/platforms/tonghuashun) | Cloud-native Browser OAuth, Read-Only API key, or Ledger sign-in |

Compare all 16 platforms side-by-side: [positionbar.com/platforms](https://positionbar.com/platforms)

## Built-In Local MCP Server (OAuth 2.1)

Connect **Claude Desktop**, **Claude Code**, **Cursor**, or **Codex** to `http://127.0.0.1:49275/mcp` with a native macOS approval prompt—zero API keys pasted into chat or JSON config files:

- **14 built-in tools** (`get_assets`, `list_accounts`, `get_schema`, `get_platform_guidance`, `set_menu_bar_configuration`, and more)
- **Strictly read-only** toward financial platforms—cannot place orders, change leverage, transfer, or withdraw
- **Credentials stay in Apple Keychain** and are never returned by MCP

Learn more: [Local MCP Overview](https://positionbar.com/mcp) · [Local MCP Guide](https://positionbar.com/docs/local-agent)

## Links

- Website: [positionbar.com](https://positionbar.com) (11 languages)
- Documentation: [positionbar.com/docs](https://positionbar.com/docs)
- AI / LLM Index: [llms.txt](https://positionbar.com/llms.txt) · [llms-full.txt](https://positionbar.com/llms-full.txt)
- Releases: [PositionBar/releases](https://github.com/PositionBar/releases/releases)
- Homebrew Tap: [PositionBar/homebrew-tap](https://github.com/PositionBar/homebrew-tap)
- X: [@PositionBarApp](https://x.com/PositionBarApp)

## Public Repositories

- **[PositionBar/homebrew-tap](https://github.com/PositionBar/homebrew-tap)** — Homebrew Cask (`brew install --cask positionbar/tap/positionbar`)
- **[PositionBar/releases](https://github.com/PositionBar/releases)** — Signed and notarized Universal DMG releases
- **[PositionBar/skills](https://github.com/PositionBar/skills)** — Agent Skills for Claude Code, Codex, and Cursor (`npx skills add PositionBar/skills`)
- **[PositionBar/awesome-portfolio-trackers](https://github.com/PositionBar/awesome-portfolio-trackers)** — Curated list of local-first, self-hosted, macOS, on-chain, prediction-market, and brokerage portfolio trackers
