# Methodology / Working

## Step-by-Step Working

### Step 1 — User Submits a Contract
The user provides a `.wasm` smart contract binary through one of two interfaces:
- **CLI:** using `curl -F "file=@contract.wasm" http://localhost:3000/api/validate`
- **Web UI:** by navigating to `http://localhost:3001`, clicking **Validate**, and selecting a `.wasm` file via the file picker

---

### Step 2 — HTTP Request Received by Rust Server
The Rust backend (running on port 3000) receives a `POST /api/validate` request with the file as `multipart/form-data`. The server extracts the binary payload from the multipart stream.

---

### Step 3 — WASM Binary Validation
The validation engine processes the binary through the following checks:

1. **Magic number check** — Verifies the file starts with the WASM magic bytes `\0asm` followed by version `0x01000000`.
2. **Section parsing** — Parses WASM sections (type, import, function, memory, export, code) for structural correctness.
3. **Export interface check** — Verifies the presence of required CosmWasm entry point exports: `instantiate`, `execute`, `query`.
4. **Memory limits** — Checks that memory declarations are within CosmWasm's allowed bounds.
5. **Size validation** — Records the binary size in bytes.

---

### Step 4 — Response Construction
The validator returns a structured result to the HTTP handler, which serializes it to JSON:

```json
// Valid contract
{ "valid": true,  "message": "WASM contract passed CosmWasm validation", "size_bytes": 134639 }

// Invalid contract
{ "valid": false, "message": "<error description>", "size_bytes": <n> }
```

---

### Step 5 — Result Displayed
- **CLI users** see the raw JSON in the terminal.
- **Web UI users** see a formatted result card on the page indicating pass/fail, the message, and the contract size.

---

## Algorithms Used

### CosmWasm WASM Validation Algorithm (Pseudocode)

```
function validate(wasm_bytes):
    if wasm_bytes[0:4] != WASM_MAGIC:
        return { valid: false, message: "Not a valid WASM file" }

    sections = parse_wasm_sections(wasm_bytes)

    if not sections.has_valid_structure():
        return { valid: false, message: "Malformed WASM sections" }

    exports = sections.get_exports()
    required = ["instantiate", "execute", "query"]

    for entry_point in required:
        if entry_point not in exports:
            return { valid: false, message: "Missing required export: " + entry_point }

    if sections.memory_pages > MAX_MEMORY_PAGES:
        return { valid: false, message: "Memory exceeds CosmWasm limits" }

    return { valid: true, message: "WASM contract passed CosmWasm validation", size: len(wasm_bytes) }
```

---

## Data Flow Diagram

```
[User / curl]
     │
     │  .wasm binary (multipart POST)
     ▼
[Rust HTTP Server — /api/validate]
     │
     │  raw bytes
     ▼
[WASM Binary Parser]
     ├── Magic number check ──────────────────────▶ FAIL → return error JSON
     ├── Section structure check ─────────────────▶ FAIL → return error JSON
     ├── CosmWasm export interface check ─────────▶ FAIL → return error JSON
     └── Memory limits check ─────────────────────▶ FAIL → return error JSON
     │
     │  all checks pass
     ▼
[Build success JSON response]
     │
     ▼
[Return to client: { valid, message, size_bytes }]
```

---

## Flowchart

```
         ┌─────────────────────┐
         │  User uploads .wasm │
         └──────────┬──────────┘
                    │
         ┌──────────▼──────────┐
         │  POST /api/validate │
         └──────────┬──────────┘
                    │
         ┌──────────▼──────────┐
         │  Valid WASM magic?  │──── NO ────▶ { valid: false }
         └──────────┬──────────┘
                   YES
         ┌──────────▼──────────┐
         │  Valid sections?    │──── NO ────▶ { valid: false }
         └──────────┬──────────┘
                   YES
         ┌──────────▼────────────────┐
         │  CosmWasm exports present?│── NO ─▶ { valid: false }
         └──────────┬────────────────┘
                   YES
         ┌──────────▼──────────┐
         │  Memory within      │
         │  limits?            │──── NO ────▶ { valid: false }
         └──────────┬──────────┘
                   YES
         ┌──────────▼──────────┐
         │  { valid: true }    │
         └─────────────────────┘
```
