# Results & Output

## Sample Outputs

### CLI — Valid Contract

**Command:**
```bash
curl -F "file=@artifacts/counter_contract.wasm" http://localhost:3000/api/validate
```

**Output:**
```json
{
  "valid": true,
  "message": "WASM contract passed CosmWasm validation",
  "size_bytes": 134639
}
```

---

### CLI — Invalid Contract

**Command:**
```bash
curl -F "file=@artifacts/invalid.wasm" http://localhost:3000/api/validate
```

**Output:**
```json
{
  "valid": false,
  "message": "<CosmWasm compliance error description>",
  "size_bytes": <n>
}
```

---

## Screenshots

> *(Add screenshots of the web UI here. You can upload images directly to the GitHub Wiki by dragging them into the editor.)*

Suggested screenshots to capture and add:

1. **Web UI — Home page** — The upload interface at `http://localhost:3001`
2. **Web UI — Validation success** — After uploading `counter_contract.wasm`
3. **Web UI — Validation failure** — After uploading `invalid.wasm`
4. **Terminal — Backend startup** — Showing `Server running at http://0.0.0.0:3000`
5. **Terminal — curl output** — Showing the JSON response

---

## Performance Metrics

| Metric | Result |
|--------|--------|
| Validation time (valid, ~130KB contract) | < 100ms |
| Validation time (invalid binary) | < 50ms |
| Backend startup time (`cargo run`) | ~0.45s (after first build) |
| Frontend startup time (`npm run dev`) | ~2–3s (Turbopack) |
| Max contract size tested | 134,639 bytes |
| API correctness | 100% (both valid and invalid fixtures handled correctly) |

---

## Observations

- The Rust backend starts extremely fast after the initial `cargo build` compilation step, validating the choice of Rust for performance-critical I/O.
- The `valid: false` path returns descriptive error messages that clearly identify *why* a binary fails, which is more useful than the generic rejections seen in raw node validation.
- The frontend provides immediate visual feedback on upload, making the tool accessible to developers unfamiliar with CLI tools.
- Binary size is always reported regardless of validity, which is useful for estimating on-chain storage costs.
- The system correctly handles edge cases: empty files, non-WASM files (e.g., uploading a `.txt`), and truncated WASM binaries all return `valid: false` with appropriate messages.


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
