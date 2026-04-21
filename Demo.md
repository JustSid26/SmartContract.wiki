# Demo Walkthrough

Although we cannot embed raw video artifacts successfully in markdown easily, here is a functional step-through of what a perfect interaction on the system executes:

**1. Connecting the System**
Upon launching the UI, the header pulses an emerald "System Online" indicator polling our Axum `/api/health` node successfully.

**2. The Validation Event**
We drag `ValidContract.sol` into the gamified dropzone. Hitting **"Full Audit"**:
- UI terminal flashes `[System] 1 file queued`
- UI flashes `[Parser] Analyzing ValidContract.sol`
- `solc` cleanly compiles the byte code in under 200ms.
- The UI rings emerald updating a `100/100` health score!

**3. Execution** 
With compiling complete, a deployment button reveals itself. We click "Connect MetaMask" allowing our bespoke wallet wrapper to trigger MetaMask cleanly masking out conflicting extensions. We accept the Sepolia gas fee. Twenty seconds later, our UI alerts:
`Deployed at 0x93AFE...` 
Flawless!
