# Obscura Swap Token Skill

## Description
This skill provides instructions for an AI Agent or Developer to execute token swaps on the Obscura Hybrid AMM protocol deployed on **Base Sepolia**. Obscura is an intent-centric DEX with privacy layers built on Rialo infrastructure.

## Environment Details
- **Network**: Base Sepolia (Chain ID: `84532`)
- **Protocol Contract**: `SimpleAMM`
- **Contract Address**: `0x944b6cB6d8621603B4a094955123dbD96e289bA2`
- **Native Block Explorer**: `https://sepolia.basescan.org/`

## Supported Tokens (Base Sepolia)
| Token | Address  | Decimals |
|-------|----------|----------|
| USDO  | `0x191798C747807ae164f2a28fA5DFb5145AcE4b6B` | 18 |
| USDT  | `0xdf273C73aE8a405d200e87b869b1C53013e5f64b` | 18 |
| USDe  | `0xCAfb242bE67dc84419750da1C69d6792907d602f` | 18 |
| GOLD  | `0xcC4c135f274AEEc398B0ED10EbE5a29a359eE88a` | 18 |
| AAPL  | `0x8cc4eeda6cFCE3EB253DA45e843330dDDfdF738A` | 18 |
| MSTR  | `0x8Ed9dE6A498d5889fFb9aB0920aBDB5Fbe9f7719` | 18 |

---

## Agent Workflow: Executing a Swap

To perform a swap from `Token A` to `Token B` on behalf of a user, the AI agent MUST execute the following two steps in sequence:

### Step 1: Approve Execution
The SimpleAMM contract MUST be approved to spend the user's input token (`Token A`).
1. Read the current allowance by calling `allowance(owner, spender)`.
2. If the allowance is less than `amountIn`, write to `Token A` executing `approve(0x944b6cB6d8621603B4a094955123dbD96e289bA2, amountIn)`.

### Step 2: Calculate Expected Output (Quote)
Always quote the exact output before swapping to configure slippage.
1. Call `getAmountOut(address tokenIn, address tokenOut, uint256 amountIn)` on `SimpleAMM` using a `eth_call` (Read).
2. The AMM uses a constant product formula with a **0.3% fee**. The returned value is the exact token amount out.
3. Calculate `minAmountOut` by subtracting max accepted slippage (e.g., 0.5%) from the predicted amount out.

### Step 3: Execute Swap
1. Make a write transaction calling `swap(address tokenIn, address tokenOut, uint256 amountIn, uint256 minAmountOut)`.

---

## Required ABIs

### SimpleAMM Interaction ABI
```json
[
  {
    "name":"getAmountOut",
    "type":"function",
    "stateMutability":"view",
    "inputs":[
      {"name":"tokenIn","type":"address"},
      {"name":"tokenOut","type":"address"},
      {"name":"amountIn","type":"uint256"}
    ],
    "outputs":[{"type":"uint256"}]
  },
  {
    "name":"swap",
    "type":"function",
    "stateMutability":"nonpayable",
    "inputs":[
      {"name":"tokenIn","type":"address"},
      {"name":"tokenOut","type":"address"},
      {"name":"amountIn","type":"uint256"},
      {"name":"minAmountOut","type":"uint256"}
    ]
  }
]
```

### Standard ERC-20 Approval ABI
```json
[
  {
    "name":"approve",
    "inputs":[
      {"name":"spender","type":"address"},
      {"name":"amount","type":"uint256"}
    ],
    "outputs":[{"type":"bool"}],
    "stateMutability":"nonpayable",
    "type":"function"
  }
]
```

---

## Example (TypeScript with Viem)
```typescript
import { createPublicClient, createWalletClient, http, parseUnits } from 'viem';
import { baseSepolia } from 'viem/chains';

const AMM_ADDRESS = "0x944b6cB6d8621603B4a094955123dbD96e289bA2";
const amountIn = parseUnits("10", 18);

// 1. Approve
await walletClient.writeContract({
  address: "0x191798C747807ae164f2a28fA5DFb5145AcE4b6B", // USDO
  abi: ERC20_ABI,
  functionName: "approve",
  args: [AMM_ADDRESS, amountIn],
});

// 2. Get Quote
const expectedOut = await publicClient.readContract({
  address: AMM_ADDRESS,
  abi: AMM_ABI,
  functionName: "getAmountOut",
  args: [TOKEN_IN, TOKEN_OUT, amountIn]
});

// Calculate 0.5% slippage
const minAmountOut = (expectedOut * 995n) / 1000n;

// 3. Swap
await walletClient.writeContract({
  address: AMM_ADDRESS,
  abi: AMM_ABI,
  functionName: "swap",
  args: [TOKEN_IN, TOKEN_OUT, amountIn, minAmountOut],
});
```
