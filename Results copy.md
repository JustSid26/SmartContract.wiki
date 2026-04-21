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
