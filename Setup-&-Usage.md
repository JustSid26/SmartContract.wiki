<html><head></head><body><h1>Setup &amp; Usage</h1>
<p>Full technical guide for installing, running, and using SmartContract locally.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/f3816006-de4b-4d2d-a7fa-0dde36343f03#prerequisites">Prerequisites</a></li>
<li><a href="https://claude.ai/chat/f3816006-de4b-4d2d-a7fa-0dde36343f03#installation">Installation</a></li>
<li><a href="https://claude.ai/chat/f3816006-de4b-4d2d-a7fa-0dde36343f03#running-the-project">Running the Project</a></li>
<li><a href="https://claude.ai/chat/f3816006-de4b-4d2d-a7fa-0dde36343f03#cli-validation">CLI Validation</a></li>
<li><a href="https://claude.ai/chat/f3816006-de4b-4d2d-a7fa-0dde36343f03#web-ui-validation">Web UI Validation</a></li>
<li><a href="https://claude.ai/chat/f3816006-de4b-4d2d-a7fa-0dde36343f03#solidity-validation">Solidity Validation</a></li>
<li><a href="https://claude.ai/chat/f3816006-de4b-4d2d-a7fa-0dde36343f03#metamask--connect--deploy">MetaMask — Connect &amp; Deploy</a></li>
<li><a href="https://claude.ai/chat/f3816006-de4b-4d2d-a7fa-0dde36343f03#api-reference">API Reference</a></li>
<li><a href="https://claude.ai/chat/f3816006-de4b-4d2d-a7fa-0dde36343f03#known-issues">Known Issues</a></li>
</ul>
<hr>
<h2>Prerequisites</h2>
<h3>Rust</h3>
<p><strong>Linux / macOS:</strong></p>
<pre><code class="language-bash">curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
</code></pre>
<p><strong>Windows:</strong> Download from <a href="https://rustup.rs/">https://rustup.rs</a></p>
<p>Verify:</p>
<pre><code class="language-bash">rustup --version
rustc --version
</code></pre>
<hr>
<h3>Node.js &amp; npm</h3>
<p><strong>Linux (Debian/Ubuntu):</strong></p>
<pre><code class="language-bash">sudo apt update
sudo apt install nodejs npm
</code></pre>
<p><strong>macOS (Homebrew):</strong></p>
<pre><code class="language-bash">brew install node
</code></pre>
<p><strong>Windows:</strong> Download the LTS <code>.msi</code> from <a href="https://nodejs.org/">https://nodejs.org</a> and run with default options.</p>
<p>Verify:</p>
<pre><code class="language-bash">node -v
npm -v
</code></pre>
<hr>
<h3>MetaMask</h3>
<p>Install the <a href="https://metamask.io/download/">MetaMask browser extension</a> and set up a wallet. Only needed if you plan to deploy contracts.</p>
<hr>
<h2>Installation</h2>
<p>Clone the repo and install frontend dependencies:</p>
<pre><code class="language-bash">git clone https://github.com/JustSid26/SmartContractCLI
cd SmartContractCLI
cd frontend &amp;&amp; npm install &amp;&amp; cd ..
</code></pre>
<hr>
<h2>Running the Project</h2>
<p>Two servers need to run simultaneously — the Rust backend and the Next.js frontend.</p>
<h3>Backend (port 3000)</h3>
<pre><code class="language-bash">cd backend
cargo run
</code></pre>
<p>Expected output:</p>
<pre><code>Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.45s
Running `target/debug/backend`
Server running at http://0.0.0.0:3000
</code></pre>
<h3>Frontend (port 3001)</h3>
<p>Open a <strong>new terminal</strong> from the root directory:</p>
<pre><code class="language-bash">cd frontend
npm run dev -- -p 3001
</code></pre>
<p>Expected output:</p>
<pre><code>▲ Next.js 16.1.6 (Turbopack)
- Local: http://localhost:3001
</code></pre>
<blockquote>
<p>⚠️ Both servers must be running at the same time for the UI to work.</p>
</blockquote>
<hr>
<h2>CLI Validation</h2>
<p>CosmWasm contracts can be validated directly via <code>curl</code> without opening the browser.</p>
<p>Navigate to the contracts directory:</p>
<pre><code class="language-bash">cd contracts/counter_contract
</code></pre>
<p><strong>Valid contract:</strong></p>
<pre><code class="language-bash">curl -F "file=@artifacts/counter_contract.wasm" http://localhost:3000/api/validate
</code></pre>
<p>Response:</p>
<pre><code class="language-json">{"valid":true,"message":"WASM contract passed CosmWasm validation","size_bytes":134639}
</code></pre>
<p><strong>Invalid contract:</strong></p>
<pre><code class="language-bash">curl -F "file=@artifacts/invalid.wasm" http://localhost:3000/api/validate
</code></pre>
<p><strong>Custom contract:</strong></p>
<p>Place your <code>.wasm</code> file in <code>contracts/counter_contract/artifacts/</code>, then:</p>
<pre><code class="language-bash">curl -F "file=@artifacts/your_contract.wasm" http://localhost:3000/api/validate
</code></pre>
<hr>
<h2>Web UI Validation</h2>
<ol>
<li>Open <a href="http://localhost:3001/">http://localhost:3001</a></li>
<li>Click <strong>Validate</strong></li>
<li>Upload a <code>.wasm</code> file</li>
<li>Click <strong>Validate</strong> — the result appears inline</li>
</ol>
<hr>
<h2>Solidity Validation</h2>
<ol>
<li>Open <a href="http://localhost:3001/">http://localhost:3001</a></li>
<li>Upload a <code>.sol</code> file using the validation interface</li>
<li>The backend runs basic rule checks and returns a result</li>
</ol>
<blockquote>
<p>ℹ️ Solidity validation is in early stages. Deep static analysis and ABI-level checks are planned for future iterations.</p>
</blockquote>
<hr>
<h2>MetaMask — Connect &amp; Deploy</h2>
<h3>Connect Your Wallet</h3>
<ol>
<li>Make sure MetaMask is installed and a wallet is set up</li>
<li>Open <a href="http://localhost:3001/">http://localhost:3001</a></li>
<li>Click <strong>Connect Wallet</strong></li>
<li>Approve the connection in the MetaMask popup</li>
<li>Your wallet address will appear in the UI</li>
</ol>
<h3>Deploy a Validated Contract</h3>
<ol>
<li>Validate a contract via the UI — it must return <strong>valid</strong></li>
<li>Connect your MetaMask wallet (above)</li>
<li>Click <strong>Deploy</strong></li>
<li>Confirm the transaction in the MetaMask popup</li>
<li>A deployment confirmation is shown once the transaction is submitted</li>
</ol>
<blockquote>
<p>⚠️ Verify you're on the correct network in MetaMask before deploying. Ensure your wallet has enough funds to cover gas fees.</p>
</blockquote>

<hr>
<h2>Known Issues</h2>
<ul>
<li><strong>Port conflicts</strong> — ensure ports <code>3000</code> and <code>3001</code> are free before starting</li>
<li><strong>Solidity validation</strong> is basic — complex patterns may not be fully handled yet</li>
<li><strong>MetaMask is browser-only</strong> — deployment is not available via CLI</li>
<li><strong>Wrong network</strong> — always check your MetaMask network before deploying to avoid failed transactions</li>
<li>Next.js may show a lockfile warning on startup; this is cosmetic and can be ignored</li>
<li>Custom contracts for CLI use must be manually placed in <code>contracts/counter_contract/artifacts/</code></li>
</ul>
<hr>


## API Reference

### `POST /api/validate`

Validates a contract file.

**Request:**

| Field  | Type   | Description                                     |
|--------|--------|-------------------------------------------------|
| `file` | Binary | `.wasm` or `.sol` contract file via multipart   |

**Response:**

```json
{
  "valid": true,
  "message": "WASM contract passed CosmWasm validation",
  "size_bytes": 134639
}
```

| Field        | Type    | Description                            |
|--------------|---------|----------------------------------------|
| `valid`      | boolean | Whether the contract passed validation |
| `message`    | string  | Human-readable result                  |
| `size_bytes` | integer | Size of the uploaded file in bytes     |

---


⬅️ Back to **[[Home]]**

*Built by [[Siddharth Lama (JustSid26)](https://github.com/JustSid26)](https://github.com/JustSid26)*