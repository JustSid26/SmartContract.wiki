# Technologies Used

## Programming Languages

| Language | Version | Usage |
|----------|---------|-------|
| **Rust** | stable (1.75+) | Backend HTTP server and Solidity/CosmWasm validation workflows |
| **TypeScript** | 5.x | Frontend application logic and type safety |
| **CSS** | 3 | Frontend styling |

---

## Frameworks & Libraries

### Backend (Rust)

| Library / Crate | Purpose |
|----------------|---------|
| `axum` *(or equivalent)* | HTTP server framework; routing and multipart file handling |
| `serde` + `serde_json` | JSON serialization/deserialization for API responses |
| `cosmwasm-vm` / custom WASM checker | Core CosmWasm binary validation logic |
| `tokio` | Async runtime for the HTTP server |
| `cargo` | Rust build system and package manager |

### Frontend (TypeScript / React)

| Library / Framework | Purpose |
|--------------------|---------|
| **Next.js 16** (Turbopack) | React meta-framework; file-based routing, dev server |
| **React 18** | Component-based UI rendering |
| **TypeScript** | Typed JavaScript superset |
| `fetch` API | HTTP calls from browser to backend |
| **CSS Modules / Tailwind** *(if applicable)* | Component styling |

---

## Tools

| Tool | Purpose |
|------|---------|
| **Git** | Version control |
| **GitHub** | Repository hosting and collaboration |
| **npm** | Frontend package management |
| **rustup** | Rust toolchain installer and version manager |
| **cargo** | Rust build, test, and dependency management |
| **curl** | CLI testing of the `/api/validate` REST endpoint |
| **Node.js** (LTS) | JavaScript runtime for Next.js dev server |
| **VS Code** *(recommended)* | IDE with Rust Analyzer and ESLint extensions |

---

## Hardware

No specialized hardware required. The system runs on any standard development machine:

| Requirement | Minimum |
|------------|---------|
| OS | macOS, Linux, or Windows (WSL2 recommended) |
| RAM | 4 GB |
| Disk | 2 GB (for Rust toolchain + node_modules) |
| Network | Not required (fully offline capable) |
| Ports | 3000 (backend), 3001 (frontend) must be free |

---

## Technology Stack Visual

```
┌──────────────────────────────────────────────────┐
│                    SmartContract                 │
├─────────────────────┬────────────────────────────┤
│     Frontend        │         Backend             │
│  Next.js 16         │  Rust (axum)           │
│  TypeScript         │  serde_json                 │
│  React 18           │  cosmwasm validator         │
│  CSS                │  tokio async runtime        │
├─────────────────────┴────────────────────────────┤
│               Build & Dev Tools                  │
│  npm · cargo · rustup · git · curl               │
└──────────────────────────────────────────────────┘
```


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
