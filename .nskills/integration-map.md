# Integration Map

How components connect and what data flows between them.

### Frontend-scaffold --> Openclaw-agent

- **Source**: Frontend-scaffold (`1dea382e`)
  - Output ports: App Context (config)
- **Target**: Openclaw-agent (`123788c0`)
  - Input ports: Agent Prompt (config)

### Stylus-rust-contract --> Smartcache-caching

- **Source**: Stylus-rust-contract (`a814d44c`)
  - Output ports: Contract Code (contract)
- **Target**: Smartcache-caching (`a39ad570`)
  - Input ports: Contract Input (contract)

### Stylus-rust-contract --> Auditware-analyzing

- **Source**: Stylus-rust-contract (`a814d44c`)
  - Output ports: Contract Code (contract)
- **Target**: Auditware-analyzing (`2c2d61c9`)
  - Input ports: Contract Input (contract)

### Stylus-rust-contract --> Frontend-scaffold

- **Source**: Stylus-rust-contract (`a814d44c`)
  - Output ports: Contract Code (contract)
- **Target**: Frontend-scaffold (`1dea382e`)
  - Input ports: Contract ABI (contract), Network Config (config)

### Smartcache-caching --> Auditware-analyzing

- **Source**: Smartcache-caching (`a39ad570`)
  - Output ports: Cached Contract (contract)
- **Target**: Auditware-analyzing (`2c2d61c9`)
  - Input ports: Contract Input (contract)

### Frontend-scaffold --> Wallet-auth

- **Source**: Frontend-scaffold (`1dea382e`)
  - Output ports: App Context (config)
- **Target**: Wallet-auth (`c1a2fc01`)
  

### Frontend-scaffold --> Rpc-provider

- **Source**: Frontend-scaffold (`1dea382e`)
  - Output ports: App Context (config)
- **Target**: Rpc-provider (`724e96d4`)
  

### Frontend-scaffold --> Dune-transaction-history

- **Source**: Frontend-scaffold (`1dea382e`)
  - Output ports: App Context (config)
- **Target**: Dune-transaction-history (`56cd33d0`)
  

### Stylus-rust-contract --> Chainlink-price-feed

- **Source**: Stylus-rust-contract (`a814d44c`)
  - Output ports: Contract Code (contract)
- **Target**: Chainlink-price-feed (`dfad9dc5`)
  

### Erc1155-stylus --> Smartcache-caching

- **Source**: Erc1155-stylus (`7f68208c`)
  - Output ports: Multi-Token Contract (contract)
- **Target**: Smartcache-caching (`a39ad570`)
  - Input ports: Contract Input (contract)

### Openclaw-agent --> Onchain-activity

- **Source**: Openclaw-agent (`123788c0`)
  - Output ports: Agent Context (config)
- **Target**: Onchain-activity (`2f2139d7`)
  - Input ports: Wallet Address (config)

### Onchain-activity --> Chain-data

- **Source**: Onchain-activity (`2f2139d7`)
  - Output ports: Activity Data (config)
- **Target**: Chain-data (`e49807cc`)
  

### Chain-data --> Dune-wallet-balances

- **Source**: Chain-data (`e49807cc`)
  - Output ports: Data Hooks (types)
- **Target**: Dune-wallet-balances (`fae4bf93`)
  

### Dune-wallet-balances --> Dune-token-price

- **Source**: Dune-wallet-balances (`fae4bf93`)
  - Output ports: Wallet Balances (types)
- **Target**: Dune-token-price (`67d21f4a`)
  

### Dune-token-price --> Erc20-stylus

- **Source**: Dune-token-price (`67d21f4a`)
  - Output ports: Token Prices (types)
- **Target**: Erc20-stylus (`03ac7ac9`)
  - Input ports: Wallet Connection (config)

### Erc20-stylus --> Erc721-stylus

- **Source**: Erc20-stylus (`03ac7ac9`)
  - Output ports: Token Contract (contract)
- **Target**: Erc721-stylus (`42e0340e`)
  - Input ports: Wallet Connection (config)

### Erc721-stylus --> Ipfs-storage

- **Source**: Erc721-stylus (`42e0340e`)
  - Output ports: NFT Contract (contract)
- **Target**: Ipfs-storage (`b8d60ab5`)
  
