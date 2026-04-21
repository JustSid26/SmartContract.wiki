# Implementation Details

The core functionality of ContractLens relies heavily on a few pivotal engineering strategies:

### 1. `validate_contract` Core Logic
Inside `routes/validate.rs`, the API endpoint differentiates between CosmWasm and Solidity.
For Solidity, the backend spins up a unique temporary directory, writes the uploaded source, invokes the `solc` compiler binary silently, extracts the output JSON, and safely removes the traces. It then deserializes the binary arrays into standard JSON objects mapping to `abi` and `bytecode` keys.

### 2. Multi-Wallet Web3 Fallbacks
In `WalletContext.tsx`, an aggressive logic gate isolates `getMetaMaskProvider()`. This prevents heavily opinionated multi-chain wallets (like Phantom) from silently hijacking the `window.ethereum.request` bindings, making sure specific EVM payloads are correctly targeted.

### 3. Mocked Event Dispatch Polling
When deploying an EVM payload, the `eth_sendTransaction` JSON-RPC triggers seamlessly. To prevent locking the UI and provide synchronous feedback, it falls back to a custom short-polling sequence interrogating `eth_getTransactionReceipt` 20 times in 2-second sweeps until a `contractAddress` crystallizes inside the window object.
