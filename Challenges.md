# Challenges

Building an advanced compilation and deployment nexus spanning multiple languages introduced intense friction:

1. **Phantom Extention Overrides**: The biggest client-side hurdle involved Phantom Wallet silently overriding native EVM requests on `window.ethereum` resulting in uncontrollable `evmAsk.js` background spam. This was patched natively by utilizing explicit provider detection mapped with `localStorage` permission toggles.

2. **Native Solc Binary Parsing**: Calling external system commands inside a non-blocking asynchronous Rust system (`tokio::process`) poses massive lifetime and IO challenges. Ensuring `solc` generated the combined JSON properly, extracted the bytevectors, and managed memory arrays accurately prior to shipping back standard hex strings required meticulous Rust deserialization mapping.

3. **Trait Bound Rust Compile Errors**: Struct expansion often caused Axum's aggressive `Handler` trait validation to collapse implicitly (specifically omitting `#[derive(Serialize)]` on the main response struct). Pinpointing generic trait breaks required deep inspection of the expansion macros.
