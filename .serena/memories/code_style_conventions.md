# Code Style & Conventions

## Solidity Version
- **Version**: `0.8.20` (strict)
- **License**: MIT

## Formatting Rules
Based on Foundry default settings:
- **Indentation**: 4 spaces (tabs)
- **Line Length**: 120 characters maximum
- **Quote Style**: Double quotes for strings
- **Bracket Spacing**: Consistent spacing in blocks

## Naming Conventions

### Contracts
- **PascalCase**: `VaultGuardians`, `VaultGuardiansBase`, `AaveAdapter`

### Functions
- **camelCase**: `updateGuardianStakePrice`, `sweepErc20s`, `depositTokensToL2`

### Variables
- **Storage Variables**: Prefix with `s_` (e.g., `s_guardianStakePrice`, `s_guardianAndDaoCut`)
- **Immutable**: No prefix, lowercase (e.g., `aavePool`, `weth`)
- **Constants**: UPPER_SNAKE_CASE (if used)
- **Function Parameters**: camelCase (e.g., `newStakePrice`, `asset`)

### Custom Errors
- **Format**: `ContractName__ErrorReason`
- **Examples**:
  - `VaultGuardians__TransferFailed`
  - `VaultGuardiansBase__NotApprovedToken`
  - `VaultShares__InvalidAddress`

### Events
- **Format**: `ContractName__EventName`
- **Examples**:
  - `VaultGuardians__UpdatedStakePrice`
  - `VaultGuardians__UpdatedFee`
  - `VaultGuardians__SweptTokens`

### Interfaces
- **Prefix**: `I` followed by PascalCase (e.g., `IVaultGuardians`, `IVaultShares`, `IPool`)

### Abstract Contracts
- **Prefix**: `A` followed by PascalCase (e.g., `AStaticTokenData`, `AStaticWethData`)

## Documentation Style

### NatSpec Comments
```solidity
/*
 * @title ContractName
 * @author Author Name
 * @notice User-facing description
 * @notice Additional context
 */
contract Example {}

/*
 * @notice Brief function description
 * @param paramName Parameter description
 * @dev Implementation details
 */
function example(uint256 paramName) {}
```

### Section Comments
```solidity
/*//////////////////////////////////////////////////////////////
                             EVENTS
//////////////////////////////////////////////////////////////*/

/*//////////////////////////////////////////////////////////////
                           FUNCTIONS
//////////////////////////////////////////////////////////////*/
```

### ASCII Art Headers
- Large ASCII art banners used in main contracts (e.g., VaultGuardians.sol)
- Created with asciiart.eu
- Headers from t11/headers style

## Import Style
- Named imports from OpenZeppelin:
```solidity
import {VaultGuardiansBase, IERC20, SafeERC20} from "./VaultGuardiansBase.sol";
import {Ownable} from "@openzeppelin/contracts/access/Ownable.sol";
```

## Security Patterns
- **Access Control**: Use `Ownable` for DAO-controlled functions
- **Safe Transfers**: Use `SafeERC20` for all token operations
- **Custom Errors**: Use custom errors instead of revert strings for gas efficiency
- **Events**: Emit events for all state changes

## Code Organization
1. Pragma and license
2. Imports
3. Contract declaration with inheritance
4. Using statements
5. Custom errors
6. Events (in dedicated section)
7. State variables
8. Constructor
9. External functions
10. Public functions
11. Internal functions
12. Private functions
