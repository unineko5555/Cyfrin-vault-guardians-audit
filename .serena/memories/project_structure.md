# Project Structure

```
8-vault-guardians-audit/
├── src/                                      # Smart contract source files
│   ├── abstract/                             # Abstract base contracts
│   │   ├── AStaticTokenData.sol             # Static token data base
│   │   ├── AStaticWethData.sol              # WETH-specific data
│   │   └── AStaticUSDCData.sol              # USDC-specific data
│   │
│   ├── dao/                                  # DAO governance contracts
│   │   ├── VaultGuardianToken.sol           # Governance token
│   │   └── VaultGuardianGovernor.sol        # Governance controller
│   │
│   ├── protocol/                             # Core protocol logic
│   │   ├── VaultGuardians.sol               # Main entry point (DAO-controlled)
│   │   ├── VaultGuardiansBase.sol           # User & guardian functionality
│   │   ├── VaultShares.sol                  # ERC4626 vault shares
│   │   └── investableUniverseAdapters/      # Protocol adapters
│   │       ├── AaveAdapter.sol              # Aave v3 integration
│   │       └── UniswapAdapter.sol           # Uniswap v2 integration
│   │
│   ├── interfaces/                           # Contract interfaces
│   │   ├── IVaultGuardians.sol              # Main contract interface
│   │   ├── IVaultShares.sol                 # Vault shares interface
│   │   ├── IVaultData.sol                   # Data structures
│   │   └── InvestableUniverseAdapter.sol    # Adapter interface
│   │
│   └── vendor/                               # External protocol interfaces
│       ├── IPool.sol                        # Aave pool interface
│       ├── DataTypes.sol                    # Aave data types
│       ├── IUniswapV2Router01.sol           # Uniswap router
│       └── IUniswapV2Factory.sol            # Uniswap factory
│
├── test/                                     # Test files
│   ├── unit/                                # Unit tests
│   ├── fuzz/                                # Fuzz tests
│   └── mocks/                               # Mock contracts for testing
│
├── lib/                                      # External dependencies
│   ├── forge-std/                           # Foundry standard library
│   └── openzeppelin-contracts/              # OpenZeppelin libraries
│
├── script/                                   # Deployment scripts
├── audit-data/                               # Audit-related documentation
├── out/                                      # Compiled contract artifacts
├── cache/                                    # Foundry cache
│
├── foundry.toml                              # Foundry configuration
├── Makefile                                  # Build automation
├── slither.config.json                       # Slither configuration
├── report.md                                 # Audit report (output)
├── coverage-report.txt                       # Coverage analysis output
└── README.md                                 # Project documentation
```

## Key Directories
- **`src/protocol/`**: Core vault guardian logic and adapters
- **`src/dao/`**: Governance token and governor contracts
- **`src/abstract/`**: Reusable base contracts for token data
- **`src/interfaces/`**: Contract interfaces for type safety
- **`src/vendor/`**: External protocol interfaces (Aave, Uniswap)
- **`test/`**: Test suites (unit, fuzz, mocks)
- **`lib/`**: Git submodule dependencies
- **`audit-data/`**: Audit findings and known issues

## Core Contracts
- **VaultGuardians.sol**: Main entry point with DAO controls
- **VaultGuardiansBase.sol**: User deposit/withdraw and guardian management
- **VaultShares.sol**: ERC4626 vault share implementation
- **AaveAdapter.sol**: Aave v3 lending integration
- **UniswapAdapter.sol**: Uniswap v2 swap/liquidity integration
