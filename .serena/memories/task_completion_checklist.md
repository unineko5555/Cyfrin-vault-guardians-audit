# Task Completion Checklist

## When Completing Any Code Task

### 1. Code Quality
- [ ] Follow naming conventions (see code_style_conventions.md)
  - [ ] Storage variables use `s_` prefix
  - [ ] Custom errors use `ContractName__ErrorReason` format
  - [ ] Events use `ContractName__EventName` format
  - [ ] Functions use camelCase
  - [ ] Contracts use PascalCase
- [ ] Add NatSpec documentation for new functions
- [ ] Use OpenZeppelin security patterns
- [ ] Follow 120-character line length limit
- [ ] Use double quotes for strings
- [ ] Organize code sections with comment blocks

### 2. Testing
- [ ] Set `RPC_URL_MAINNET` environment variable (for fork tests)
- [ ] Run tests: `forge test` or `make test`
- [ ] Verify all tests pass
- [ ] Run verbose tests if failures: `forge test -vvv`
- [ ] Check gas usage: `forge snapshot` (if relevant)
- [ ] Review test coverage: `forge coverage` or `make coverage`

### 3. Code Formatting
- [ ] Format code: `make format` or `forge fmt`
- [ ] Verify no formatting violations

### 4. Security Analysis
- [ ] Run Slither: `make slither`
- [ ] Review and address critical/high findings
- [ ] Document accepted risks for medium/low findings
- [ ] Check for common vulnerabilities:
  - [ ] Reentrancy
  - [ ] Access control
  - [ ] Integer overflow/underflow
  - [ ] External call safety
  - [ ] Input validation

### 5. Compilation
- [ ] Clean build: `make clean && make build`
- [ ] Verify no compilation errors
- [ ] Check compiler warnings
- [ ] Verify Solidity version is 0.8.20

### 6. Documentation
- [ ] Update relevant NatSpec comments
- [ ] Document security assumptions
- [ ] Note any known issues
- [ ] Update README.md if needed (only if explicitly requested)

### 7. Version Control
- [ ] Review changes: `git diff`
- [ ] Stage files: `git add <files>`
- [ ] Commit with descriptive message
- [ ] Verify commit scope matches audit scope

## Security Audit Specific Checklist

### When Analyzing Contracts
- [ ] Check for reentrancy vulnerabilities (external calls before state changes)
- [ ] Verify access control (onlyOwner, role-based permissions)
- [ ] Review ERC4626 vault implementation (deposit/withdraw/redeem logic)
- [ ] Analyze adapter security (Aave, Uniswap integrations)
- [ ] Check for front-running risks
- [ ] Verify guardian stake enforcement
- [ ] Analyze deposit/withdrawal flows
- [ ] Verify event emissions for all state changes
- [ ] Check SafeERC20 usage for all token operations
- [ ] Review fee calculation logic
- [ ] Validate input parameters (zero-address checks, etc.)
- [ ] Check for precision loss in arithmetic
- [ ] Review upgrade mechanisms (if upgradeable)
- [ ] Verify DAO governance controls

### When Analyzing ERC4626 Vaults
- [ ] Check deposit/withdraw/redeem functions
- [ ] Verify share price calculations
- [ ] Check for inflation attacks
- [ ] Verify totalAssets() accuracy
- [ ] Check previewDeposit/previewRedeem consistency
- [ ] Verify maxDeposit/maxWithdraw limits

### When Analyzing Adapters
- [ ] Verify protocol-specific integrations (Aave/Uniswap)
- [ ] Check for slippage protection
- [ ] Verify approval mechanisms
- [ ] Check for stuck funds scenarios
- [ ] Verify error handling for external calls

### When Writing Audit Reports
- [ ] Categorize severity (Critical/High/Medium/Low/Informational)
- [ ] Provide clear vulnerability description
- [ ] Include proof of concept (PoC) with code
- [ ] Suggest specific mitigation strategies
- [ ] Reference exact file paths and line numbers
- [ ] Test exploits in isolated environment
- [ ] Document impact and likelihood
- [ ] Cross-reference known issues in audit-data/

## Quick Pre-Commit Commands
```bash
# Run all quality checks
make format && make build && make test && make slither
```

## Environment Setup Reminder
```bash
# Always set before running tests
export RPC_URL_MAINNET="your_mainnet_rpc_url"
```
