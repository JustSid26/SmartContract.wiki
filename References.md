# References

## Research Papers

1. **Luu, L., Chu, D. H., Olickel, H., Saxena, P., & Hobor, A. (2016).**  
   *Making Smart Contracts Smarter.*  
   ACM CCS 2016.  
   https://eprint.iacr.org/2016/633.pdf

2. **Harz, D., & Knottenbelt, W. (2018).**  
   *Towards Safer Smart Contracts: A Survey of Languages and Verification Methods.*  
   arXiv:1805.01209.  
   https://arxiv.org/abs/1805.01209

3. **Haas, A., Rossberg, A., Schuff, D. L., Titzer, B. L., Holman, M., Gohman, D., ... & Bastien, J. F. (2017).**  
   *Bringing the Web Up to Speed with WebAssembly.*  
   OOPSLA 2017.  
   https://dl.acm.org/doi/10.1145/3062341.3062363

4. **Liu, Z., Qian, P., Wang, X., Zhu, L., He, Q., & Ji, S. (2021).**  
   *Smart Contract Vulnerability Detection: From Pure Neural Network to Interpretable Graph Feature and Expert Pattern Fusion.*  
   IJCAI 2021.  
   https://arxiv.org/abs/2106.09282

5. **Frey, E. (2020).**  
   *CosmWasm: A Secure Smart Contract Platform for the Cosmos Ecosystem.*  
   CosmWasm Technical Documentation.  
   https://book.cosmwasm.com

---

## Official Documentation

| Resource | URL |
|----------|-----|
| CosmWasm Book (official guide) | https://book.cosmwasm.com |
| CosmWasm GitHub | https://github.com/CosmWasm/cosmwasm |
| Rust Documentation | https://doc.rust-lang.org/book/ |
| axum Documentation | https://actix.rs/docs/ |
| Next.js Documentation | https://nextjs.org/docs |
| WebAssembly Specification | https://webassembly.github.io/spec/ |
| Rust async book | https://rust-lang.github.io/async-book/ |
| serde_json crate | https://docs.rs/serde_json |

---

## Tools & Libraries

| Tool | URL |
|------|-----|
| Rust / rustup | https://rustup.rs |
| Cargo (Rust package manager) | https://crates.io |
| Node.js | https://nodejs.org |
| npm | https://npmjs.com |
| React | https://react.dev |
| TypeScript | https://www.typescriptlang.org |
| Git | https://git-scm.com |

---

## Related Projects

| Project | URL |
|---------|-----|
| cosmwasm-check (official CLI validator) | https://github.com/CosmWasm/cosmwasm/tree/main/packages/vm |
| Osmosis (CosmWasm chain) | https://github.com/osmosis-labs/osmosis |
| Juno Network | https://github.com/CosmosContracts/juno |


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
