# Obscura AI Agent Skills

Welcome to the Obscura AI Agent Skills repository folder! 

This directory contains pre-configured instructions and execution context formatted as Markdown (`.md`) files. These files are designed to be ingested by autonomous AI Coding Assistants (e.g., Claude Code, OpenDevin, Cursor, AutoGen) or directly integrated into your own dApp's LLM system prompts.

By loading these skill files, an AI Agent instantly learns how to interpret user intent and correctly compose blockchain transactions for the Obscura Protocol.

## Available Skills

| Skill File | Description |
|------------|-------------|
| [`obscura-swap.md`](./obscura-swap.md) | Teaches an AI agent how to perform AMM Swaps, fetch quotes, and execute trades using the `SimpleAMM` contract. |
| [`obscura-shield.md`](./obscura-shield.md) | Teaches an AI agent how to interact with the RialoPrivacyPool, shielding public tokens into confidential `c`-variants. |

## How to Use These Skills

### 1. In AI Coding Assistants (Claude Code, Cursor, Cline, etc.)
If you are developing a frontend or bot that interacts with Obscura:
- Point your AI assistant to this folder.
- Prompt: *"Read the skills in `/skills` and write a TypeScript function that swaps 100 USDO for GOLD for my user."*
The AI will automatically parse the addresses, ABIs, and workflows inside the `.md` files to generate perfect, ready-to-run code.

### 2. In LangChain / LangGraph / AutoGen (Python/TS)
If you are building a custom AI Web3 Agent:
- Load the contents of the target `.md` file into your Agent's `system_prompt` or system context window.
- The AI will inherently understand how to map user intents (e.g., "Shield 50 dollars") to the required `approve()` and `shield()` function calls listed in the document.

### 3. OpenClaw / Frameworks
Place these files in your framework's `/skills` directory or inject them via Context Injection. The markdown structure ensures the model optimally parses `Environment Details`, `Workflows`, and `ABIs`.

## Contributing
When adding a new skill to the Obscura protocol:
1. Define the **Workflow** (Step-by-step logic, edge cases, approvals).
2. Define the **Required ABIs** (Only include the necessary fragments).
3. Provide a **Code Example**.
4. Use standard Markdown headings (`##`) to separate boundaries.
