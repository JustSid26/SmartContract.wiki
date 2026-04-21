# Methodology

The realization of ContractLens follows a strict, sequential pipeline methodology:

### Phase 1: Security Validation
When a `.sol` or `.wasm` file is dropped into the application:
1. The payload traverses to the Rust backend.
2. If `Solidity`, it leverages `solang-parser`'s AST traversal to heuristically flag `msg.value` anomalies, `tx.origin` vulnerabilities, mathematical bounds, etc.

### Phase 2: Arbitrary Compilation
If the contract is deemed mathematically sound:
1. The Rust environment invokes the `solc` pipeline through `std::process::Command`.
2. Output mappings are strictly parsed capturing the resulting `ABI` and raw `Bytecode`.
3. Hexadecimal bytevectors are injected back into the `ValidationResponse` struct and returned to the UI.

### Phase 3: Client-Side Deployment Execution
Upon user demand:
1. The application ensures the target provider is injected (MetaMask for EVM, Keplr for Wasm).
2. It requests connection initialization.
3. For EVM, it packages the bytecode directly into a raw `eth_sendTransaction` JSON-RPC call. For WASM, it triggers `client.upload()` and `client.instantiate()`.
4. It polls `eth_getTransactionReceipt` recursively until an active `contractAddress` is localized.
