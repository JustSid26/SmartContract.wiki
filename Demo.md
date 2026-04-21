# Demo

## Video Demo

> *(Add a video walkthrough link here — YouTube or Google Drive works best for GitHub Wikis.)*

**Suggested format:**
```
[![SmartContract Demo](thumbnail_url)](https://youtu.be/your-video-id)
```

---

## Live Demo Walkthrough

### 1. Starting the System

**Backend:**
```bash
cd backend
cargo run
# → Server running at http://0.0.0.0:3000
```

**Frontend (new terminal):**
```bash
cd frontend
npm run dev -- -p 3001
# → http://localhost:3001
```

---

### 2. CLI Demo — Valid Contract

```bash
cd contracts/counter_contract
curl -F "file=@artifacts/counter_contract.wasm" http://localhost:3000/api/validate
```

**Result:**
```json
{"valid":true,"message":"WASM contract passed CosmWasm validation","size_bytes":134639}
```

---

### 3. CLI Demo — Invalid Contract

```bash
curl -F "file=@artifacts/invalid.wasm" http://localhost:3000/api/validate
```

**Result:**
```json
{"valid":false,"message":"<error>","size_bytes":<n>}
```

---

## Screenshots

> *(Drag and drop your screenshots directly into the GitHub Wiki editor to upload and embed them. Suggested captures below.)*

### Web UI — Upload Page
*Screenshot of the frontend at `http://localhost:3001` showing the file picker and "Validate" button.*

### Web UI — Valid Result
*Screenshot showing the green success state after uploading `counter_contract.wasm`.*

### Web UI — Invalid Result
*Screenshot showing the red failure state and error message after uploading `invalid.wasm`.*

### Terminal — Backend Running
*Screenshot of the terminal showing `Server running at http://0.0.0.0:3000`.*

---

## Architecture Diagram Reference

![System Architecture](https://github.com/JustSid26/SmartContract/raw/main/docs/SmartContract.png)

---

## Tech Stack Logos

![TypeScript](https://github.com/JustSid26/SmartContract/raw/main/docs/ts-logo.webp) ![React](https://github.com/JustSid26/SmartContract/raw/main/docs/react-logo.webp) ![Rust](https://github.com/JustSid26/SmartContract/raw/main/docs/rust-logo.webp)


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
