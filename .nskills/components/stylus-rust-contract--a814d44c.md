# Stylus Rust Contract

| Field | Value |
|-------|-------|
| Type | `stylus-rust-contract` |
| ID | `a814d44c` |
| Category | contracts |
| Tags | rust, stylus, arbitrum, custom |
| Description | Build Rust smart contracts for Arbitrum |

## Configuration

| Setting | Value |
|---------|-------|
| Network | arbitrum-sepolia |
| Example Type | counter |
| Contract Name | MyContract |
| Contract Code |  |

## Environment Variables

| Key | Description | Required | Secret | Default |
|-----|-------------|----------|--------|---------|
| `STYLUS_RPC_URL` | Arbitrum RPC URL for deployment | Yes | No | https://sepolia-rollup.arbitrum.io/rpc |
| `DEPLOYER_PRIVATE_KEY` | Private key for deployment | Yes | Yes |  |

## File Structure

This component would generate the following files:

- `contracts/mycontracts/src/lib.rs`

## Integration Points

**Provides to:**
- Smartcache-caching (`a39ad570`)
- Auditware-analyzing (`2c2d61c9`)
- Frontend-scaffold (`1dea382e`)
- Chainlink-price-feed (`dfad9dc5`)

