# Literature Survey / Related Work

## Research Papers & Articles

### 1. "Making Smart Contracts Smarter" — Luu et al. (2016)
**Source:** ACM CCS 2016  
**Summary:** This foundational paper introduced **Oyente**, one of the first symbolic execution tools for finding bugs in Ethereum smart contracts. The authors identified four major vulnerability classes: transaction-ordering dependence, timestamp dependence, mishandled exceptions, and reentrancy. The paper established the need for automated pre-deployment analysis tools and is widely cited as the starting point for smart contract security research.  
**Relevance:** Directly motivates SmartContract's validation-before-deployment philosophy.

---

### 2. "A Survey of Smart Contract Formal Verification Methods" — Harz & Knottenbelt (2018)
**Source:** arXiv:1805.01209  
**Summary:** Surveys formal verification approaches for smart contracts including model checking, theorem proving, and runtime verification. Concludes that while formal methods provide the strongest guarantees, lightweight static checks (like WASM binary validation) are more practical for everyday developer workflows due to lower computational overhead.  
**Relevance:** Supports the design choice of a fast binary-level validator over a full formal verifier.

---

### 3. "CosmWasm: A Secure Smart Contract Platform for the Cosmos Ecosystem" — Ethan Frey (2020)
**Source:** CosmWasm Technical Blog / Documentation  
**Summary:** Introduces the CosmWasm execution model — WASM-based contracts with a sandboxed VM, actor model for message passing, and strict interface requirements (instantiate, execute, query entry points). Explains why WASM was chosen over EVM bytecode: portability, sandboxing, and multi-language support.  
**Relevance:** Forms the core technical foundation of SmartContract's validator; the compliance rules checked by the Rust engine are derived from this specification.

---

### 4. "WebAssembly: A New Hope" — Haas et al. (2017)
**Source:** OOPSLA 2017  
**Summary:** The original academic paper describing the WebAssembly binary format, its type system, and execution semantics. Establishes WASM as a safe, portable compilation target with well-defined validation rules at the binary level.  
**Relevance:** The low-level WASM structural checks in SmartContract's validator (section headers, type validity, import/export tables) are grounded in the validation rules described here.

---

### 5. "Smart Contract Vulnerability Detection: From Pure Neural Network to Interpretable Graph Feature and Expert Pattern Fusion" — Liu et al. (2021)
**Source:** IJCAI 2021  
**Summary:** Proposes a hybrid approach combining graph neural networks with expert-defined vulnerability patterns for detecting contract bugs. While focused on Solidity/EVM, the paper's taxonomy of vulnerability types (arithmetic overflow, re-entrancy, access control) informs the types of logical issues that a validator should warn about beyond mere binary compliance.  
**Relevance:** Informs the future roadmap for adding semantic-level checks to SmartContract beyond structural validation.

---

## Existing Tools & Technologies

| Tool | Platform | Type | Key Limitation |
|------|----------|------|----------------|
| `cosmwasm-check` | CosmWasm | CLI binary checker | No web UI, no REST API |
| Oyente | Ethereum/EVM | Symbolic execution | EVM only, no WASM support |
| Slither | Ethereum/EVM | Static analysis | Solidity source required, not binary |
| Mythril | Ethereum/EVM | Security analyzer | EVM only |
| Remix IDE | Ethereum/EVM | Web IDE + analyzer | No CosmWasm/WASM support |
| Hardhat | Ethereum/EVM | Dev framework | EVM-specific, requires testnet |
| **SmartContract** | Solidity + CosmWasm | REST API + Web UI | *(this project)* |

---

## Comparison Table

| Feature | `cosmwasm-check` | Remix IDE | SmartContract |
|---------|-----------------|-----------|---------------|
| CosmWasm WASM support | ✅ | ❌ | ✅ |
| Solidity workflow support | ❌ | ✅ | ✅ |
| Web UI | ❌ | ✅ | ✅ |
| REST API | ❌ | ❌ | ✅ |
| Offline / no node needed | ✅ | ⚠️ (partial) | ✅ |
| CI/CD integrable | ⚠️ (script only) | ❌ | ✅ |
| Structured JSON response | ❌ | ❌ | ✅ |
| Binary size reporting | ❌ | ❌ | ✅ |


---

## Solidity Support, Wallet Connection, and Deployment

### Solidity Contract Support

The platform also supports Solidity contract workflows in addition to CosmWasm validation.
Users can select the Solidity mode from the frontend validator interface and upload `.sol` files.
The frontend sends the selected file to the backend validation API through the same user flow.
For Solidity responses, the backend can return compiled artifacts such as ABI and bytecode.
This enables a continuous path from validation to deployment readiness inside one interface.

### Wallet Connection Workflow

For Solidity and EVM-compatible deployment, wallet integration is handled through MetaMask.
The UI provides a wallet connect button that requests account access from the browser wallet provider.
Connected account state is retained in frontend context so deploy actions can use the active address.
If no wallet is detected, the UI prevents deployment and prompts the user with a clear error.
For CosmWasm workflows, Keplr wallet integration is used with explicit testnet chain configuration.

### Contract Deployment Flow

After successful validation, users can trigger deployment from the file result row in the UI.
For Solidity, deployment uses the returned bytecode and sends a transaction via `eth_sendTransaction`.
The app then polls transaction receipt status until a contract address is available.
When deployment succeeds, the deployed contract address is displayed in the interface.
For CosmWasm, deployment follows upload and instantiate steps through `SigningCosmWasmClient`.
This design keeps validation, wallet authorization, and deployment in one cohesive experience.

### Operational Notes

Deployment actions are intentionally available only for contracts that pass validation first.
This gating reduces accidental deployment of malformed or unverified contract artifacts.
Wallet-related failures are reported to the user to support quick recovery and retries.
Using this combined flow improves developer productivity during local testing and demos.
