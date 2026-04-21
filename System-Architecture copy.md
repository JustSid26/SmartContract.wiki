# System Architecture

## Architecture Diagram

![System Architecture](https://github.com/JustSid26/SmartContract/raw/main/docs/SmartContract.png)

> *The diagram above illustrates the full request/response flow between the user, the Next.js frontend, the Rust backend, and the WASM validation engine.*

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
- **Role:** Renders the web UI; accepts `.wasm` file input from the user via a file picker; sends a `multipart/form-data` POST request to the backend; displays the JSON validation result (valid/invalid, message, size).
- **Key file:** `frontend/app/` — Next.js App Router pages and components

---

### 2. Backend — Rust HTTP Server
- **Port:** 3000
- **Language:** Rust
- **Role:** Receives file upload requests at `POST /api/validate`; passes the binary to the validation engine; returns a JSON response.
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
- **Role:** Reads the `.wasm` binary; checks CosmWasm interface compliance (entry points: `instantiate`, `execute`, `query`); validates WASM section structure (type section, import/export tables, memory limits).
- **Returns:** a structured result that the HTTP layer serializes to JSON.

---

### 4. Smart Contract Artifacts — WASM Binaries
- **Location:** `contracts/counter_contract/artifacts/`
- **Purpose:** Test fixtures. Includes `counter_contract.wasm` (valid) and `invalid.wasm` (intentionally malformed) for development and demonstration.

---

## Request Flow

```
User (Browser / curl)
        │
        │  POST /api/validate  (multipart, .wasm file)
        ▼
┌─────────────────────┐
│  Next.js Frontend   │  ──(proxies or direct call)──▶  ┌──────────────────────┐
│  (port 3001)        │                                  │  Rust HTTP Server    │
└─────────────────────┘                                  │  (port 3000)         │
                                                         │                      │
                                                         │  ┌────────────────┐  │
                                                         │  │ WASM Validator │  │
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
| Validation logic | Rust (inline) | CosmWasm WASM binary compliance checking |
| `contracts/` | WASM binaries | Test artifacts (valid + invalid) |
| `docs/` | PNG, webp | Architecture diagrams and logo assets |
