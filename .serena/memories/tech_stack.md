# Tech Stack

## Core Technologies
- **Solidity**: `0.8.20`
- **Foundry**: Smart contract development framework
  - Forge: Testing and building
  - Anvil: Local blockchain
- **OpenZeppelin Contracts**: Security-audited libraries
  - `Ownable` - Access control
  - `IERC20`, `SafeERC20` - Token standards
  - `ERC4626` - Tokenized vault standard

## Development Tools
- **Slither**: Static analysis security scanner
- **Forge Coverage**: Test coverage analysis
- **Forge Snapshot**: Gas usage tracking

## External Protocol Integrations
- **Aave v3**: Lending protocol for yield generation
- **Uniswap v2**: DEX for token swaps and liquidity

## Dependencies (lib/)
- `forge-std` - Foundry testing framework
- `openzeppelin-contracts` - Security patterns and ERC standards

## Platform
- **OS**: macOS (Darwin)
- **Git**: Version control
- **Chain**: Ethereum Mainnet
- **RPC Requirements**: Mainnet RPC URL for fork testing

## Token Standards
- **ERC20**: Base token interface (WETH, LINK, USDC)
- **ERC4626**: Tokenized vault standard for vault shares
