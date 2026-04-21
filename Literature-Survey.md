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
| **SmartContract** | CosmWasm | REST API + Web UI | *(this project)* |

---

## Comparison Table

| Feature | `cosmwasm-check` | Remix IDE | SmartContract |
|---------|-----------------|-----------|---------------|
| CosmWasm WASM support | ✅ | ❌ | ✅ |
| Web UI | ❌ | ✅ | ✅ |
| REST API | ❌ | ❌ | ✅ |
| Offline / no node needed | ✅ | ⚠️ (partial) | ✅ |
| CI/CD integrable | ⚠️ (script only) | ❌ | ✅ |
| Structured JSON response | ❌ | ❌ | ✅ |
| Binary size reporting | ❌ | ❌ | ✅ |
