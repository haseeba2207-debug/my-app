# Architecture

## Dependency Graph

```mermaid
graph TD
  a814d44c["Stylus-rust-contract (stylus-rust-contract)"]
  7f68208c["Erc1155-stylus (erc1155-stylus)"]
  1dea382e["Frontend-scaffold (frontend-scaffold)"]
  dfad9dc5["Chainlink-price-feed (chainlink-price-feed)"]
  a39ad570["Smartcache-caching (smartcache-caching)"]
  123788c0["Openclaw-agent (openclaw-agent)"]
  c1a2fc01["Wallet-auth (wallet-auth)"]
  724e96d4["Rpc-provider (rpc-provider)"]
  56cd33d0["Dune-transaction-history (dune-transaction-history)"]
  2c2d61c9["Auditware-analyzing (auditware-analyzing)"]
  2f2139d7["Onchain-activity (onchain-activity)"]
  e49807cc["Chain-data (chain-data)"]
  fae4bf93["Dune-wallet-balances (dune-wallet-balances)"]
  67d21f4a["Dune-token-price (dune-token-price)"]
  03ac7ac9["Erc20-stylus (erc20-stylus)"]
  42e0340e["Erc721-stylus (erc721-stylus)"]
  b8d60ab5["Ipfs-storage (ipfs-storage)"]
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

## Execution / Implementation Order

1. **Stylus-rust-contract** (`a814d44c`)
2. **Erc1155-stylus** (`7f68208c`)
3. **Frontend-scaffold** (`1dea382e`)
4. **Chainlink-price-feed** (`dfad9dc5`)
5. **Smartcache-caching** (`a39ad570`)
6. **Openclaw-agent** (`123788c0`)
7. **Wallet-auth** (`c1a2fc01`)
8. **Rpc-provider** (`724e96d4`)
9. **Dune-transaction-history** (`56cd33d0`)
10. **Auditware-analyzing** (`2c2d61c9`)
11. **Onchain-activity** (`2f2139d7`)
12. **Chain-data** (`e49807cc`)
13. **Dune-wallet-balances** (`fae4bf93`)
14. **Dune-token-price** (`67d21f4a`)
15. **Erc20-stylus** (`03ac7ac9`)
16. **Erc721-stylus** (`42e0340e`)
17. **Ipfs-storage** (`b8d60ab5`)
