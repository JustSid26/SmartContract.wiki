# Objectives and Scope

## Project Objectives

- **Validate CosmWasm WASM binaries** — Detect structural errors, non-compliance with CosmWasm interface standards, and invalid bytecode before deployment.
- **Build a production-grade Rust HTTP server** — Expose validation logic as a REST API endpoint (`POST /api/validate`) that accepts multipart file uploads.
- **Develop an accessible web interface** — Create a Next.js (TypeScript/React) frontend that allows non-CLI users to validate contracts visually through a browser.
- **Provide structured validation responses** — Return machine-readable JSON (`valid`, `message`, `size_bytes`) so results can be consumed by CI/CD pipelines or other tools.
- **Support both CLI and UI workflows** — Use `curl` for automation and the web UI for interactive testing.
- **Ship test fixtures** — Include sample valid and invalid `.wasm` files so new users can test the system immediately without needing their own contracts.
- **Keep infrastructure minimal** — Run entirely locally with no blockchain node, testnet, or cloud dependency.

---

## Scope of the Project

### In Scope

- WASM binary validation against CosmWasm standards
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
| **Pre-deployment checks** | Developers validate `.wasm` binaries locally before submitting to a CosmWasm-compatible chain |
| **CI/CD integration** | The REST API can be called in GitHub Actions or Jenkins pipelines to gate PRs on contract validity |
| **Education** | Students learning CosmWasm can instantly see why a contract fails validation |
| **Audit assistance** | Security auditors use the tool as a first-pass binary check before deeper manual review |
| **Tooling for IDEs** | Can be wrapped as a VS Code extension or language server plugin |

---

## Expected Outcomes

- A fully functional local validator that correctly identifies valid and invalid CosmWasm `.wasm` files.
- A REST API returning structured JSON validation results in under 500ms for typical contract sizes.
- A browser UI that provides a clean, friction-free validation experience.
- Documentation sufficient for a new developer to clone and run the project within 10 minutes.
- Demonstrated test cases for both valid (`counter_contract.wasm`) and invalid (`invalid.wasm`) inputs.
