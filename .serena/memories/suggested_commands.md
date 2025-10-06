# Suggested Commands

## Essential Development Commands

### Building & Compilation
```bash
make build          # Compile contracts
forge build         # Alternative compilation
make clean          # Clean build artifacts
```

### Testing
```bash
make test           # Run all tests
forge test          # Alternative test command
forge test -vvv     # Verbose test output with stack traces
forge test --match-test <testName>  # Run specific test
forge test --match-contract <ContractName>  # Run tests in specific contract
```

**Important**: Set `RPC_URL_MAINNET` environment variable for fork tests:
```bash
export RPC_URL_MAINNET="https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY"
```

### Test Coverage
```bash
make coverage                   # Generate coverage report
forge coverage                  # Alternative coverage command
forge coverage --report debug   # Detailed coverage analysis
make coverage-report            # Save coverage to coverage-report.txt
```

### Gas Profiling
```bash
make snapshot       # Create gas snapshot
forge snapshot      # Alternative snapshot command
```

### Code Formatting
```bash
make format         # Format Solidity code
forge fmt           # Alternative format command
```

### Security Analysis
```bash
make slither        # Run Slither static analysis
```

### Local Development
```bash
make anvil          # Start local blockchain
                    # Uses mnemonic: "test test test test test test test test test test test junk"
                    # Block time: 1 second
                    # Steps tracing enabled
```

### Dependency Management
```bash
make install        # Install forge-std and OpenZeppelin
forge install       # Alternative install command
make update         # Update dependencies
forge update        # Alternative update command
make remove         # Remove all dependencies and modules
```

### Project Scope
```bash
make scope          # Display source tree
make scopefile      # Generate scope.txt file
```

## macOS-Specific Utilities
```bash
ls -la              # List files with details
find . -name "*.sol"  # Find Solidity files
grep -r "pattern" src/  # Search in source
tree src/           # View directory tree (if installed)
git status          # Check git status
git log             # View commit history
git log --oneline -10  # View last 10 commits
```

## Audit Workflow Commands
```bash
# 1. Setup environment
export RPC_URL_MAINNET="your_mainnet_rpc_url"
make install && make build

# 2. Run tests
make test

# 3. Check coverage
make coverage-report

# 4. Security analysis
make slither

# 5. Review findings
cat report.md
cat coverage-report.txt
```

## Complete Quality Check
```bash
# Run all quality checks in sequence
make format && make build && make test && make coverage && make slither
```

## Troubleshooting Commands
```bash
# Clear cache and rebuild
make clean && make build

# Reinstall dependencies
make remove && make install

# Check Foundry version
forge --version
anvil --version

# Update Foundry
foundryup
```
