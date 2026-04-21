# System Architecture

## Architecture Diagram

<img width="550" height="400" alt="SmartContract" src="https://github.com/user-attachments/assets/eb0e60a2-f657-443f-a20a-194f88f626ee" />

> *The diagram above illustrates the full request/response flow between the user, the Next.js frontend, the Rust backend, and the smart contract validation engine.*

---

## Architecture Overview

SmartContract follows a **client-server architecture** with a clear separation between:

- The **presentation layer** (Next.js frontend, port 3001)
- The **application/API layer** (Rust HTTP server, port 3000)
- The **validation engine** (embedded Rust library using `cosmwasm-vm` / WASM checker)

There is no database layer — validation is stateless. Each request is self-contained.

---

## Component Description

### 1. Frontend — Next.js (TypeScript/React)
- **Port:** 3001
- **Framework:** Next.js 16 with Turbopack
- **Role:** Renders the web UI; accepts `.sol` and `.wasm` input via file picker or drag-and-drop; sends a `multipart/form-data` POST request to the backend; displays structured validation output and deploy readiness.
- **Key file:** `frontend/app/` — Next.js App Router pages and components

---

### 2. Backend — Rust HTTP Server
- **Port:** 3000
- **Language:** Rust
- **Role:** Receives file upload requests at `POST /api/validate`; routes Solidity and CosmWasm artifacts through validation logic; returns a JSON response.
- **Key file:** `backend/src/main.rs`
- **Response format:**
```json
{
  "valid": true,
  "message": "WASM contract passed CosmWasm validation",
  "size_bytes": 134639
}
```

---

### 3. Validation Engine — Rust Library
- **Embedded in:** the backend binary (no external process)
- **Role:** Applies chain-aware checks: Solidity validation/compile path for `.sol` and CosmWasm binary/interface checks for `.wasm` artifacts.
- **Returns:** a structured result that the HTTP layer serializes to JSON.

---

### 4. Smart Contract Artifacts
- **Location:** `contracts/counter_contract/artifacts/`
- **Purpose:** Test fixtures. Includes `counter_contract.wasm` (valid) and `invalid.wasm` (intentionally malformed) for development and demonstration.

---

## Request Flow

```
User (Browser / curl)
        │
        │  POST /api/validate  (multipart, .sol or .wasm file)
        ▼
┌─────────────────────┐
│  Next.js Frontend   │  ──(proxies or direct call)──▶  ┌──────────────────────┐
│  (port 3001)        │                                  │  Rust HTTP Server    │
└─────────────────────┘                                  │  (port 3000)         │
                                                         │                      │
                                                         │  ┌────────────────┐  │
                                                         │  │ Contract Validator │  │
                                                         │  │ (Rust library) │  │
                                                         │  └────────────────┘  │
                                                         └──────────────────────┘
                                                                  │
                                                         JSON Response
                                                         { valid, message, size_bytes }
```

---

## Module Summary

| Module | Technology | Responsibility |
|--------|-----------|----------------|
| `frontend/` | Next.js 16, TypeScript, React | Web UI, file upload, result display |
| `backend/src/` | Rust | HTTP server, request routing, JSON serialization |
| Validation logic | Rust (inline) | Solidity and CosmWasm validation pathways |
| `contracts/` | Solidity + WASM artifacts | Test artifacts (valid + invalid) |
| `docs/` | PNG, webp | Architecture diagrams and logo assets |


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
