# Technologies Used

## Programming Languages

| Language | Version | Usage |
|----------|---------|-------|
| **Rust** | stable (1.75+) | Backend HTTP server and WASM validation engine |
| **TypeScript** | 5.x | Frontend application logic and type safety |
| **CSS** | 3 | Frontend styling |

---

## Frameworks & Libraries

### Backend (Rust)

| Library / Crate | Purpose |
|----------------|---------|
| `actix-web` *(or equivalent)* | HTTP server framework; routing and multipart file handling |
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
│  Next.js 16         │  Rust (actix-web)           │
│  TypeScript         │  serde_json                 │
│  React 18           │  cosmwasm validator         │
│  CSS                │  tokio async runtime        │
├─────────────────────┴────────────────────────────┤
│               Build & Dev Tools                  │
│  npm · cargo · rustup · git · curl               │
└──────────────────────────────────────────────────┘
```
