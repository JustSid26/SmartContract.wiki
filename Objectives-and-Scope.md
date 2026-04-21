# Objectives and Scope

## Project Objectives

- **Validate Solidity and CosmWasm contracts** — Detect malformed artifacts and pre-deployment compliance issues before deployment.
- **Build a production-grade Rust HTTP server** — Expose validation logic as a REST API endpoint (`POST /api/validate`) that accepts multipart file uploads.
- **Develop an accessible web interface** — Create a Next.js (TypeScript/React) frontend that allows non-CLI users to validate contracts visually through a browser.
- **Provide structured validation responses** — Return machine-readable JSON (`valid`, `message`, `size_bytes`) so results can be consumed by CI/CD pipelines or other tools.
- **Support both CLI and UI workflows** — Use `curl` for automation and the web UI for interactive testing.
- **Ship test fixtures** — Include sample contract inputs so new users can test the system immediately without needing their own contracts.
- **Keep infrastructure minimal** — Run entirely locally with no blockchain node, testnet, or cloud dependency.

---

## Scope of the Project

### In Scope

- Solidity and CosmWasm validation workflows with chain-aware handling
- REST API with file upload support
- Web UI with file picker and validation result display
- Local execution (Rust backend + Next.js frontend)
- CLI usage via `curl`

### Out of Scope

- Actual on-chain contract deployment
- Support for EVM/Solidity contracts
- Multi-user authentication or role-based access
- Continuous integration plugin (planned for future)
- Gas estimation or execution simulation

---

## Applications / Use Cases

| Use Case | Description |
|----------|-------------|
| **Pre-deployment checks** | Developers validate `.sol` and `.wasm` artifacts locally before submitting to supported chains |
| **CI/CD integration** | The REST API can be called in GitHub Actions or Jenkins pipelines to gate PRs on contract validity |
| **Education** | Students learning Solidity and CosmWasm can instantly see why a contract fails validation |
| **Audit assistance** | Security auditors use the tool as a first-pass binary check before deeper manual review |
| **Tooling for IDEs** | Can be wrapped as a VS Code extension or language server plugin |

---

## Expected Outcomes

- A fully functional local validator that handles Solidity and CosmWasm contract validation workflows.
- A REST API returning structured JSON validation results in under 500ms for typical contract sizes.
- A browser UI that provides a clean, friction-free validation experience.
- Documentation sufficient for a new developer to clone and run the project within 10 minutes.
- Demonstrated test cases for both valid and invalid contract inputs across supported formats.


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
