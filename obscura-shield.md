# Obscura Privacy Shield Skill

## Description
This skill provides instructions for an AI Agent or Developer to execute asset shielding and unshielding on Obscura's Privacy Protocol deployed on **Base Sepolia**. Obscura uses Rialo Encryption Extension (REX) simulated on testnet via the `RialoPrivacyPool` smart contract.

## Environment Details
- **Network**: Base Sepolia (Chain ID: `84532`)
- **Protocol Contract**: `RialoPrivacyPool`
- **Contract Address**: `0xA7e722Bb7b1FFeb14fbcd64e747B714C10eC5a45`

## Mechanism Overview
- **Shielding**: Deposits public ERC-20 tokens into the privacy pool. The balance is converted to a confidential alias (e.g., USDO -> cUSDO).
- **Unshielding**: Withdraws confidential balance from the privacy pool back to the user's public ERC-20 token address.

---

## Agent Workflow: Executing Shield

When asked to "shield", "protect", or "encrypt" an asset, the AI agent MUST:

### Step 1: Approve Execution
The `RialoPrivacyPool` contract MUST be approved to spend the chosen public ERC-20 token.
1. Check allowance for `0xA7e722Bb7b1FFeb14fbcd64e747B714C10eC5a45` on the base ERC-20 contract (e.g., USDO).
2. If insufficient, execute `approve(0xA7e722Bb7b1FFeb14fbcd64e747B714C10eC5a45, amount)`.

### Step 2: Call Shield
1. Execute `shield(address token, uint256 amount)` on the Privacy Pool contract.
2. The user's public token balance will decrease, and their private encrypted balance will increase.

---

## Agent Workflow: Executing Unshield

When asked to "unshield", "reveal", or "decrypt" an asset, the AI agent MUST:

### Step 1: Check Encrypted Balance
1. Query `getEncryptedBalance(address user, address token)` on `0xA7e722Bb7b1FFeb14fbcd64e747B714C10eC5a45`.
2. Ensure the returned value is `>=` the amount to unshield.

### Step 2: Call Unshield
**No approval is required for unshielding** since the tokens are already custodied by the pool.
1. Execute `unshield(address token, uint256 amount)` on the Privacy Pool contract.
2. The user will receive the public ERC-20 tokens in their wallet.

---

## Required ABIs

### RialoPrivacyPool ABI
```json
[
  {
    "name":"shield",
    "type":"function",
    "stateMutability":"nonpayable",
    "inputs":[
      {"name":"token","type":"address"},
      {"name":"amount","type":"uint256"}
    ]
  },
  {
    "name":"unshield",
    "type":"function",
    "stateMutability":"nonpayable",
    "inputs":[
      {"name":"token","type":"address"},
      {"name":"amount","type":"uint256"}
    ]
  },
  {
    "name":"getEncryptedBalance",
    "type":"function",
    "stateMutability":"view",
    "inputs":[
      {"name":"user","type":"address"},
      {"name":"token","type":"address"}
    ],
    "outputs":[{"type":"uint256"}]
  }
]
```

---

## Example (TypeScript with Viem)

```typescript
import { parseUnits } from 'viem';

const PRIVACY_POOL = "0xA7e722Bb7b1FFeb14fbcd64e747B714C10eC5a45";
const USDO_ADDRESS = "0x191798C747807ae164f2a28fA5DFb5145AcE4b6B";
const amount = parseUnits("50", 18);

// ========== SHIELDING ==========
// 1. Approve
await walletClient.writeContract({
  address: USDO_ADDRESS,
  abi: ERC20_ABI,
  functionName: "approve",
  args: [PRIVACY_POOL, amount],
});

// 2. Shield
await walletClient.writeContract({
  address: PRIVACY_POOL,
  abi: PRIVACY_POOL_ABI,
  functionName: "shield",
  args: [USDO_ADDRESS, amount],
});


// ========== UNSHIELDING ==========
// 1. Verify Encrypted Balance
const encryptedBalance = await publicClient.readContract({
  address: PRIVACY_POOL,
  abi: PRIVACY_POOL_ABI,
  functionName: "getEncryptedBalance",
  args: [USER_ADDRESS, USDO_ADDRESS],
});

if (encryptedBalance >= amount) {
  // 2. Unshield (No approval needed)
  await walletClient.writeContract({
    address: PRIVACY_POOL,
    abi: PRIVACY_POOL_ABI,
    functionName: "unshield",
    args: [USDO_ADDRESS, amount],
  });
}
```
