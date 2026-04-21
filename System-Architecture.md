# System Architecture

ContractLens is built on a modernized split-stack architecture, utilizing a highly optimized, asynchronous Next.js frontend communicating with a multi-threaded Rust Axum API suite.

## The Frontend Layer
- **Framework**: Next.js 16 featuring Turbopack for near-instant hot-reloading.
- **Styling**: Tailwind CSS 4 utilizing specialized glassmorphic token integrations and complex SVG animations.
- **Context Engines**: Global React Contexts intercepting and isolating wallet bindings (`window.ethereum` for EVM; Keplr `window.keplr` for Osmosis) allowing components to gracefully respond to state mutations.

## The Backend Layer
- **Framework**: Rust `axum` with `tokio` asynchronous runtimes.
- **Security Check engine**: `solang-parser` generating Abstract Syntax Trees (AST) to heuristically sweep for security flags.
- **Compilation Engine**: A static local binary binding for `solc`. Temporary payload isolation allows the system to read a `.sol` payload, flush it to a tempfile, hit it with `solc --combined-json abi,bin`, and pipe the serialized bytevectors directly back via a JSON payload.

## High-Level Topology
`[Client UI (Next.js)] <---HTTP JSON---> [Rust Validation/Compilation Node] ---> [Blockchain Nodes via Ethers/Keplr]`
