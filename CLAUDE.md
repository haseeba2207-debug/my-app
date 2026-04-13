# My App

> A Web3 application composed with [N]skills.

**Network**: Arbitrum Sepolia (Chain ID: 421614) — Testnet
**Keywords**: 

---

## Architecture

```mermaid
graph TD
  a814d44c["Stylus Rust Contract"]
  7f68208c["ERC-1155 Multi-Token"]
  1dea382e["Frontend"]
  dfad9dc5["Chainlink Price Feed"]
  a39ad570["SmartCache Caching"]
  123788c0["OpenClaw"]
  c1a2fc01["Wallet Auth"]
  724e96d4["RPC Provider"]
  56cd33d0["Transaction History"]
  2c2d61c9["Auditware Analyzer"]
  2f2139d7["Onchain Activity"]
  e49807cc["Chain Data"]
  fae4bf93["Wallet Balances"]
  67d21f4a["Token Price"]
  03ac7ac9["ERC-20 Token"]
  42e0340e["ERC-721 NFT"]
  b8d60ab5["IPFS Storage"]
  1dea382e --> 123788c0
  a814d44c --> a39ad570
  a814d44c --> 2c2d61c9
  a814d44c --> 1dea382e
  a39ad570 --> 2c2d61c9
  1dea382e --> c1a2fc01
  1dea382e --> 724e96d4
  1dea382e --> 56cd33d0
  a814d44c --> dfad9dc5
  7f68208c --> a39ad570
  123788c0 --> 2f2139d7
  2f2139d7 --> e49807cc
  e49807cc --> fae4bf93
  fae4bf93 --> 67d21f4a
  67d21f4a --> 03ac7ac9
  03ac7ac9 --> 42e0340e
  42e0340e --> b8d60ab5
```

## Components

| Component | Type | Category | User Prompt |
|-----------|------|----------|-------------|
| Stylus Rust Contract | `stylus-rust-contract` | contracts | (none) |
| ERC-1155 Multi-Token | `erc1155-stylus` | contracts | (none) |
| Frontend | `frontend-scaffold` | app | (none) |
| Chainlink Price Feed | `chainlink-price-feed` | protocols | (none) |
| SmartCache Caching | `smartcache-caching` | contracts | (none) |
| OpenClaw | `openclaw-agent` | agents | (none) |
| Wallet Auth | `wallet-auth` | app | (none) |
| RPC Provider | `rpc-provider` | app | (none) |
| Transaction History | `dune-transaction-history` | analytics | (none) |
| Auditware Analyzer | `auditware-analyzing` | contracts | (none) |
| Onchain Activity | `onchain-activity` | agents | (none) |
| Chain Data | `chain-data` | app | (none) |
| Wallet Balances | `dune-wallet-balances` | analytics | (none) |
| Token Price | `dune-token-price` | analytics | (none) |
| ERC-20 Token | `erc20-stylus` | contracts | (none) |
| ERC-721 NFT | `erc721-stylus` | contracts | (none) |
| IPFS Storage | `ipfs-storage` | app | (none) |

## Implementation Order

Build the project in this order (respects dependencies):

1. **Stylus Rust Contract** (`stylus-rust-contract`) — see `.nskills/components/stylus-rust-contract--a814d44c.md`
2. **ERC-1155 Multi-Token** (`erc1155-stylus`) — see `.nskills/components/erc1155-stylus--7f68208c.md`
3. **Frontend** (`frontend-scaffold`) — see `.nskills/components/frontend-scaffold--1dea382e.md`
4. **Chainlink Price Feed** (`chainlink-price-feed`) — see `.nskills/components/chainlink-price-feed--dfad9dc5.md`
5. **SmartCache Caching** (`smartcache-caching`) — see `.nskills/components/smartcache-caching--a39ad570.md`
6. **OpenClaw** (`openclaw-agent`) — see `.nskills/components/openclaw-agent--123788c0.md`
7. **Wallet Auth** (`wallet-auth`) — see `.nskills/components/wallet-auth--c1a2fc01.md`
8. **RPC Provider** (`rpc-provider`) — see `.nskills/components/rpc-provider--724e96d4.md`
9. **Transaction History** (`dune-transaction-history`) — see `.nskills/components/dune-transaction-history--56cd33d0.md`
10. **Auditware Analyzer** (`auditware-analyzing`) — see `.nskills/components/auditware-analyzing--2c2d61c9.md`
11. **Onchain Activity** (`onchain-activity`) — see `.nskills/components/onchain-activity--2f2139d7.md`
12. **Chain Data** (`chain-data`) — see `.nskills/components/chain-data--e49807cc.md`
13. **Wallet Balances** (`dune-wallet-balances`) — see `.nskills/components/dune-wallet-balances--fae4bf93.md`
14. **Token Price** (`dune-token-price`) — see `.nskills/components/dune-token-price--67d21f4a.md`
15. **ERC-20 Token** (`erc20-stylus`) — see `.nskills/components/erc20-stylus--03ac7ac9.md`
16. **ERC-721 NFT** (`erc721-stylus`) — see `.nskills/components/erc721-stylus--42e0340e.md`
17. **IPFS Storage** (`ipfs-storage`) — see `.nskills/components/ipfs-storage--b8d60ab5.md`

## Environment Variables

| Key | Description | Required | Default |
|-----|-------------|----------|---------|
| `STYLUS_RPC_URL` | Arbitrum RPC URL for deployment | Yes | https://sepolia-rollup.arbitrum.io/rpc |
| `DEPLOYER_PRIVATE_KEY` | Private key for deployment | Yes |  |
| `NEXT_PUBLIC_ERC1155_ADDRESS` | Deployed ERC1155 multi-token address | No |  |
| `PRIVATE_KEY` | Private key for deployment and transactions | Yes |  |
| `ERC1155_DEPLOYMENT_API_URL` | URL of the ERC1155 deployment API | No | http://localhost:4002 |
| `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` | WalletConnect Cloud project ID for wallet connections | Yes |  |
| `NEXT_PUBLIC_APP_NAME` | Application name displayed in wallet dialogs | No | My DApp |
| `CHAINLINK_FEED_ADDRESS` | Chainlink Data Feed contract address (AggregatorV3Interface) | Yes | 0x639Fe6ab55C921f74e7fac1ee960C0B6293ba612 |
| `CHAINLINK_CHAIN` | Chain for Chainlink feed (e.g. ARBITRUM or ARBITRUM_SEPOLIA) | Yes | ARBITRUM |
| `NEXT_PUBLIC_ALCHEMY_API_KEY` | Alchemy API key for RPC access | Yes |  |
| `DUNE_API_KEY` | Dune Analytics API key for blockchain data queries | Yes |  |
| `ALCHEMY_API_KEY` | Alchemy API key for fetching onchain activity | Yes |  |
| `NEXT_PUBLIC_ONCHAIN_NETWORK` | Network for onchain activity (arbitrum or arbitrum-sepolia) | Yes | arbitrum |
| `NEXT_PUBLIC_TOKEN_ADDRESS` | Deployed ERC20 token address | No |  |
| `ERC20_DEPLOYMENT_API_URL` | URL of the ERC20 deployment API | No | http://localhost:4000 |
| `NEXT_PUBLIC_NFT_ADDRESS` | Deployed ERC721 NFT address | No |  |
| `ERC721_DEPLOYMENT_API_URL` | URL of the ERC721 deployment API | No | http://localhost:4001 |
| `PINATA_API_KEY` | Pinata API key | Yes |  |
| `PINATA_SECRET_KEY` | Pinata secret API key | Yes |  |
| `NEXT_PUBLIC_PINATA_GATEWAY` | Pinata gateway URL | No | https://gateway.pinata.cloud |

## Key Dependencies

| Package | Version |
|---------|---------|
| `next` | `^14.2.0` |
| `react` | `^18.3.0` |
| `react-dom` | `^18.3.0` |
| `wagmi` | `^2.12.0` |
| `viem` | `^2.21.0` |
| `@tanstack/react-query` | `^5.51.0` |
| `@rainbow-me/rainbowkit` | `^2.1.0` |
| `clsx` | `^2.1.0` |
| `tailwind-merge` | `^2.2.0` |
| `ethers` | `^6.13.0` |
| `lucide-react` | `^0.400.0` |
| `@radix-ui/react-select` | `^2.0.0` |
| `@types/node` | `^20.0.0` |
| `@types/react` | `^18.3.0` |
| `@types/react-dom` | `^18.3.0` |
| `typescript` | `^5.4.0` |
| `eslint` | `^8.57.0` |
| `eslint-config-next` | `^14.2.0` |
| `tailwindcss` | `^3.4.0` |
| `postcss` | `^8.4.0` |
| `autoprefixer` | `^10.4.0` |

## Detailed Component Specs

- [Stylus Rust Contract](.nskills/components/stylus-rust-contract--a814d44c.md)
- [ERC-1155 Multi-Token](.nskills/components/erc1155-stylus--7f68208c.md)
- [Frontend](.nskills/components/frontend-scaffold--1dea382e.md)
- [Chainlink Price Feed](.nskills/components/chainlink-price-feed--dfad9dc5.md)
- [SmartCache Caching](.nskills/components/smartcache-caching--a39ad570.md)
- [OpenClaw](.nskills/components/openclaw-agent--123788c0.md)
- [Wallet Auth](.nskills/components/wallet-auth--c1a2fc01.md)
- [RPC Provider](.nskills/components/rpc-provider--724e96d4.md)
- [Transaction History](.nskills/components/dune-transaction-history--56cd33d0.md)
- [Auditware Analyzer](.nskills/components/auditware-analyzing--2c2d61c9.md)
- [Onchain Activity](.nskills/components/onchain-activity--2f2139d7.md)
- [Chain Data](.nskills/components/chain-data--e49807cc.md)
- [Wallet Balances](.nskills/components/dune-wallet-balances--fae4bf93.md)
- [Token Price](.nskills/components/dune-token-price--67d21f4a.md)
- [ERC-20 Token](.nskills/components/erc20-stylus--03ac7ac9.md)
- [ERC-721 NFT](.nskills/components/erc721-stylus--42e0340e.md)
- [IPFS Storage](.nskills/components/ipfs-storage--b8d60ab5.md)

## Additional Context

- [Project Configuration](.nskills/project.md)
- [Full Architecture Details](.nskills/architecture.md)
- [All Environment Variables](.nskills/environment.md)
- [Verified Dependencies](.nskills/dependencies.md)
- [Scripts Reference](.nskills/scripts.md)
- [Integration Map](.nskills/integration-map.md)

---

*Generated by [[N]skills](https://www.nskills.xyz) — Compose N skills for your Web3 project.*
