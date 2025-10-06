# Vault Guardians - Project Overview

## Purpose
Vault Guardians is an **ERC4626 vault management protocol** that allows users to deposit ERC20 tokens into vaults managed by human fund managers called "vault guardians". This is an **audit-focused security project** for analyzing smart contract vulnerabilities.

## Key Functionality
- **User Deposits**: Users deposit ERC20s (WETH, LINK, USDC) into guardian-managed ERC4626 vaults
- **Guardian Management**: Guardians invest funds into a restricted "investable universe":
  - Aave v3 (lending protocol)
  - Uniswap v2 (DEX)
  - None (just hold tokens)
- **Performance Fees**: Guardians earn fees based on vault performance
- **Guardian Staking**: Anyone can become a guardian by staking a required amount
- **DAO Governance**: DAO controls pricing parameters and receives performance cuts
- **Upgradeable Protocol**: Can add/modify investable universe protocols

## User Flow
1. User deposits ERC20 into a guardian's vault
2. Guardian automatically moves funds based on their strategy
3. Guardian can update strategy settings and move funds anytime
4. User calls `redeem` or `withdraw` to exit the pool

## Key Actors
- **Vault Guardians**: Fund managers who invest user deposits for yield
- **Users**: Token depositors seeking yield
- **DAO**: Governs pricing parameters and earns performance cuts
- **Adapters**: Protocol-specific contracts (Aave, Uniswap) for investing

## Target Deployment
- **Ethereum Mainnet**: Primary deployment chain
- **Supported Tokens**:
  - WETH: 0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2
  - LINK: 0x514910771af9ca656af840dff83e8264ecf986ca
  - USDC: 0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48

## Audit Scope
- **Commit Hash**: (To be specified)
- **Solidity Version**: 0.8.20
- **In-Scope Contracts**: All contracts in `src/` directory
- **Known Issues**: All issues in `audit-data/` folder are known
- **Assumptions**: USDC proxy/pause risks are out of scope

## Security Model
- Guardians cannot move funds outside the investable universe
- Performance-based incentives align guardian and user interests
- DAO-controlled upgrades for protocol evolution
- Guardian stake requirement ensures skin in the game
