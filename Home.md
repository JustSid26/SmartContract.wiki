# SmartContract — Smart Contract Validator

## Team Members

| Name | Roll No | GitHub |
|------|---------|--------|
| Siddharth Lama | *(add roll no)* | [@JustSid26](https://github.com/JustSid26) |

## Guide / Faculty

*(Add your faculty/guide name here)*

## Project Domain

**Web Development · Blockchain / Web3 · Cybersecurity**

---

## Short Description

SmartContract is a full-stack smart contract validation and deployment platform built with a **Rust** backend and a **Next.js (TypeScript/React)** frontend. It allows developers to upload `.wasm` smart contract binaries and validate them against CosmWasm standards via a REST API or a browser-based UI. The system provides instant feedback on contract validity, byte size, and error messages, significantly reducing the friction of auditing on-chain logic before deployment.

---

## Problem Statement

Smart contracts, once deployed on a blockchain, are **immutable**. Logical errors, malformed bytecode, or violations of platform standards (e.g., CosmWasm) result in irreversible failures — loss of funds, broken dApps, or exploitable vulnerabilities. There is currently no lightweight, developer-friendly tool that lets teams validate `.wasm` contract binaries locally or via a simple web interface before committing them to a network.

---

## Objectives

- Build a Rust-based validation engine that checks `.wasm` smart contracts for CosmWasm compliance.
- Expose validation logic through a clean REST API (`/api/validate`).
- Provide a Next.js web UI for non-CLI users to upload and validate contracts visually.
- Support both valid and intentionally invalid contract testing.
- Keep the system lightweight, fast, and runnable without external blockchain infrastructure.

---

## Key Features

- ✅ **WASM Validation** — Checks contract binary structure and CosmWasm compliance
- 🌐 **REST API** — `POST /api/validate` endpoint for CLI and programmatic use
- 🖥️ **Web UI** — Drag-and-drop file upload with live validation response
- ⚡ **Rust Backend** — High-performance, memory-safe server running on port 3000
- 🔍 **Detailed Feedback** — Returns `valid`, `message`, and `size_bytes` per contract
- 🧪 **Test Fixtures** — Ships with both a valid and an invalid `.wasm` for testing

---

## Wiki Navigation

| Page | Description |
|------|-------------|
| [Introduction](Introduction) | Background, motivation, and proposed solution |
| [Objectives and Scope](Objectives-and-Scope) | Goals, scope, and use cases |
| [Literature Survey](Literature-Survey) | Related work and existing tools |
| [System Architecture](System-Architecture) | Architecture diagram and component breakdown |
| [Technologies Used](Technologies-Used) | Full tech stack |
| [Methodology](Methodology) | Step-by-step system working |
| [Implementation](Implementation) | Setup, code structure, key snippets |
| [Results](Results) | Outputs and observations |
| [Challenges](Challenges) | Problems faced and limitations |
| [Future Scope](Future-Scope) | Planned improvements |
| [Conclusion](Conclusion) | Summary and learnings |
| [References](References) | Papers, docs, and links |
| [Demo](Demo) | Screenshots and demo links |
