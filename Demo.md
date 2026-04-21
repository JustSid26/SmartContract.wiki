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
