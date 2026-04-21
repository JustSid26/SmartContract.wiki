# Literature Survey

To engineer ContractLens, extensive research was conducted on existing Web3 developer environments:

### Remix IDE
Remix offers an excellent browser-native compilation solution. However, its UI remains heavily cluttered and deeply intimidating for new developers. ContractLens isolates the "Compile & Deploy" flow into a vastly simpler, gamified "Bento Box" UI.

### Hardhat / Foundry
These represent the gold standard of EVM frameworks. Yet, they are fundamentally CLI-first and require complex local configurations (`hardhat.config.js` or `foundry.toml`). ContractLens borrows the compilation mechanics (`solc`) of these tools but abstracts the execution securely onto a Rust backend.

### CosmWasm Ecosystem Toolkit
Deployment on Cosmos traditionally relies on `osmosisd` CLI tools which are notoriously verbose. Integrating `SigningCosmWasmClient` along with the Keplr extension in ContractLens drastically reduces the CosmWasm deployment curve from hours of CLI troubleshooting down to 2 clicks.
