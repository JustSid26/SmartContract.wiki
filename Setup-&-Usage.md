# Setup and Usage

Getting ContractLens running locally requires parallel launching of the Rust compilation node and the Next.js visual interface.

### 1. Rust Backend Setup
Ensure you have `cargo` and `rustup` installed globally.
You also *must* place a functional matching system `solc` compiler binary inside the `/backend` directory natively!
```bash
cd backend
cargo run
```
The node will bind automatically to port `:3000`.

### 2. Next.js Frontend Setup
Ensure you have `npm` and `node` installed locally.
```bash
cd frontend
npm install
npm run dev -- -p 3001
```
*(We operate on `:3001` to avoid colliding with standard Rust endpoints).*

### 3. Extensions & Usage
To deploy logic, make sure that:
*   You have **MetaMask** installed and switched to the **Sepolia Testnet**.
*   You have **Keplr** installed and switched to the **Osmosis Testnet**.
Drop a valid `/contracts/ValidContract.sol` file into the UI, click "Full Audit", let it compile, and ultimately click "Deploy".
