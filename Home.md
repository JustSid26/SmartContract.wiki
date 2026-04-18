<html><head></head><body><h1>SmartContract</h1>
<p>A full-stack smart contract validation and deployment system. Upload a contract, validate it against deterministic rules, and deploy it on-chain — all from a single interface.</p>
<hr>
<h2>What It Does</h2>
<p>Smart contracts are hard to audit. A small logical error or malformed bytecode can cause exploits, broken state transitions, or failed deployments. SmartContract solves this by introducing a <strong>rule-based validator layer</strong> between the developer and the chain.</p>
<p>It supports two contract types:</p>
<ul>
<li><strong>CosmWasm</strong> — validates <code>.wasm</code> binary files via CLI or web UI</li>
<li><strong>Solidity</strong> — validates <code>.sol</code> source files via the web UI (basic checks)</li>
</ul>
<p>Once a contract is validated, the user can connect their <strong>MetaMask wallet</strong> and deploy it directly from the browser.</p>
<hr>
<h2>System Architecture</h2>
<p><img src="https://github.com/JustSid26/SmartContract/raw/main/docs/SmartContract.png" alt="System Architecture"></p>
<p>The user uploads a contract through the CLI or web UI. The frontend sends it to the Rust backend, which runs validation checks and returns a structured result. If valid, the user can trigger deployment via MetaMask.</p>
<hr>
<h2>Tech Stack</h2>

Layer | Technology
-- | --
Backend | Rust
Frontend | TypeScript, React, Next.js
Styling | CSS
Wallet | MetaMask (ethers.js / window.ethereum)
Contracts | CosmWasm (.wasm), Solidity (.sol)


<hr>
<h2>Repository Structure</h2>
<pre><code>SmartContract/
├── backend/              # Rust HTTP server — validation logic &amp; API
│   ├── src/
│   └── target/
├── contracts/
│   └── counter_contract/ # Sample CosmWasm contracts (valid + invalid)
│       └── artifacts/    # .wasm binaries for testing
├── docs/                 # Architecture diagrams and assets
├── frontend/             # Next.js web application
│   ├── app/
│   ├── lib/
│   └── public/
├── .gitignore
└── README.md
</code></pre>
<hr>
<p>➡️ Ready to run it? Head over to the <strong>[[Setup &amp; Usage]]</strong> page.</p>
<p><em>Built by <a href="https://github.com/JustSid26">Siddharth Lama (JustSid26)</a></em></p></body></html># SmartContract

A full-stack smart contract validation and deployment system. Upload a contract, validate it against deterministic rules, and deploy it on-chain — all from a single interface.

---

## What It Does

Smart contracts are hard to audit. A small logical error or malformed bytecode can cause exploits, broken state transitions, or failed deployments. SmartContract solves this by introducing a **rule-based validator layer** between the developer and the chain.

It supports two contract types:

- **CosmWasm** — validates `.wasm` binary files via CLI or web UI
- **Solidity** — validates `.sol` source files via the web UI (basic checks)

Once a contract is validated, the user can connect their **MetaMask wallet** and deploy it directly from the browser.

---

## System Architecture

![System Architecture](https://github.com/JustSid26/SmartContract/raw/main/docs/SmartContract.png)

The user uploads a contract through the CLI or web UI. The frontend sends it to the Rust backend, which runs validation checks and returns a structured result. If valid, the user can trigger deployment via MetaMask.

---

## Tech Stack

| Layer     | Technology                               |
|-----------|------------------------------------------|
| Backend   | Rust                                     |
| Frontend  | TypeScript, React, Next.js               |
| Styling   | CSS                                      |
| Wallet    | MetaMask (ethers.js / `window.ethereum`) |
| Contracts | CosmWasm (`.wasm`), Solidity (`.sol`)    |

---

## Features

| Feature                      | Status      |
|-----------------------------|-------------|
| CosmWasm `.wasm` validation  | ✅ Complete  |
| CLI validation               | ✅ Complete  |
| Web UI                       | ✅ Complete  |
| Solidity `.sol` validation   | 🔧 Basic    |
| MetaMask wallet connect      | ✅ Complete  |
| Deploy via MetaMask          | ✅ Complete  |

---

## Repository Structure

```
SmartContract/
├── backend/              # Rust HTTP server — validation logic & API
│   ├── src/
│   └── target/
├── contracts/
│   └── counter_contract/ # Sample CosmWasm contracts (valid + invalid)
│       └── artifacts/    # .wasm binaries for testing
├── docs/                 # Architecture diagrams and assets
├── frontend/             # Next.js web application
│   ├── app/
│   ├── lib/
│   └── public/
├── .gitignore
└── README.md
```

---

➡️ Ready to run it? Head over to the **[[Setup & Usage]]** page.

*Built by [[Siddharth Lama (JustSid26)](https://github.com/JustSid26)](https://github.com/JustSid26)*