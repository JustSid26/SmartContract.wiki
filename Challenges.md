# Challenges & Limitations

## Challenges Faced During Development

### 1. Rust Learning Curve for Web Server Development
Setting up an async HTTP server in Rust with multipart file upload support required understanding several Rust-specific concepts simultaneously: the ownership model, async/await with `tokio`, and the `actix-web` middleware chain. Debugging borrow checker errors in async contexts was particularly time-consuming for a developer more familiar with garbage-collected languages.

---

### 2. CORS Configuration Between Frontend and Backend
The frontend (port 3001) and backend (port 3000) run on different ports, triggering browser CORS restrictions. Configuring the Rust server to respond with appropriate `Access-Control-Allow-Origin` headers — and handling the preflight `OPTIONS` request — required careful middleware setup that is not immediately obvious from basic `actix-web` examples.

---

### 3. Multipart File Streaming in Rust
Handling `multipart/form-data` in Rust is more verbose than in Node.js or Python. The async streaming API requires manually collecting byte chunks from the stream, which is error-prone if chunk boundaries are mishandled. Ensuring the full file is collected before passing to the validator was a non-trivial implementation detail.

---

### 4. Next.js Port Conflict & Workspace Root Warning
Running both the frontend and backend locally on separate ports led to occasional port conflicts. Additionally, Next.js 16 with Turbopack generated workspace root warnings due to multiple `package-lock.json` files being detected across the project directory, requiring documentation of the correct startup commands.

---

### 5. Identifying CosmWasm Compliance Rules
The exact set of checks that define a "valid" CosmWasm contract (required exports, memory limits, disallowed imports) is spread across CosmWasm documentation and source code rather than a single specification document. Consolidating these rules into a working validator required reading CosmWasm source code and cross-referencing documentation.

---

### 6. Testing with Intentionally Invalid Contracts
Generating a `.wasm` file that is *structurally* invalid (not just logically wrong) required understanding the WASM binary format at the byte level. Creating `invalid.wasm` as a useful test fixture — one that triggers a clear, meaningful error rather than a generic parser crash — required careful crafting.

---

## Limitations of the System

| Limitation | Description |
|------------|-------------|
| **CosmWasm-only** | The validator only supports CosmWasm/Cosmos WASM contracts. EVM (Solidity/Vyper), NEAR, Solana (SBF), and other blockchain contract formats are not supported. |
| **Static analysis only** | The system checks binary structure and interface compliance. It does **not** simulate execution, detect logical vulnerabilities (re-entrancy, overflow), or perform gas estimation. |
| **No deployment** | SmartContract validates contracts but does not deploy them to any network (testnet or mainnet). |
| **Single file at a time** | The current API accepts one `.wasm` file per request. Batch validation is not supported. |
| **No authentication** | The REST API has no authentication or rate limiting. Running it in a public network without a reverse proxy is insecure. |
| **No persistent history** | Validation results are not stored. There is no history, dashboard, or logging of past validations. |
| **Hardcoded ports** | The backend defaults to port 3000 and the frontend to port 3001 with no environment variable configuration in the current implementation. |
