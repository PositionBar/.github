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

- **[PositionBar/homebrew-tap](https://github.com/PositionBar/homebrew-tap)** — Official Homebrew Cask (`brew install --cask positionbar/tap/positionbar`)
- **[PositionBar/releases](https://github.com/PositionBar/releases)** — Signed & notarized Universal DMG releases
- **[PositionBar/positionbar-mcp](https://github.com/PositionBar/positionbar-mcp)** — Built-in Local OAuth 2.1 MCP server docs, 14-tool schema (`tools.json`), client configs & registry manifest
- **[PositionBar/readonly-portfolio-api-matrix](https://github.com/PositionBar/readonly-portfolio-api-matrix)** — Open factual matrix comparing read-only portfolio API, OAuth & public-address capabilities across all 16 supported venues
