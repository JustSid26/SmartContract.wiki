# Objectives and Scope

## Primary Objectives
1. **Unify Validation and Compilation**: Merge security validation (AST parsing) and compilation (`solc` for EVM) into a single, cohesive asynchronous backend sequence.
2. **Abstract Deployment Hooks**: Provide an invisible transition from validation straight into deployment without forcing the user to switch into command-line utilities.
3. **Multi-Wallet Support in Browser**: Wire raw `window.ethereum` and Keplr configurations seamlessly behind an intuitive Next.js frontend overlay.
4. **Resilient UX**: Create a real-time terminal logging system and graphical health score representation, establishing trust through extreme transparency of backend operations.

## Scope of the System
ContractLens currently targets:
- **Solidity (.sol)**: Validation, Compilation (via native `solc` extraction), and EVM Deployment (MetaMask/EVM Standard Provider).
- **CosmWasm (.wasm)**: Validation (Wasm verification) and Deployment (Keplr via Osmosis Testnet).

Our roadmap deliberately excludes highly complex cross-chain bridging operations but firmly establishes ContractLens as an all-encompassing development nexus for single-contract architectures across the two largest DApp ecosystems.
