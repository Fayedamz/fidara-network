

## D-009: Verified Testnet toolchain and deployment

**Decision:** Use Rust `1.93.0`, target `wasm32v1-none`, `soroban-sdk = 30.0.0`, Stellar CLI `30.0.1`, Node.js `26.14.0` for local verification, and the Testnet native asset contract as the demo stake token.

**Evidence:** Rust 1.93.0, the wasm target, Rustfmt, Clippy, Stellar CLI 30.0.1, `cargo fmt --check`, `cargo clippy --locked -- -D warnings`, `cargo test --locked` (70 passed), and `stellar contract build` were run successfully. The CLI release used the architecture-matched official asset `stellar-cli-30.0.1-aarch64-unknown-linux-gnu.tar.gz`, whose SHA-256 was `145785bb4bfd9711a7af1b4cf13a38ae31034421401a5fed061be35baf01373a`.

**Official sources:** [Stellar CLI](https://developers.stellar.org/docs/tools/cli), [Testnet deployment guide](https://developers.stellar.org/docs/build/smart-contracts/getting-started/deploy-to-testnet), [software versions](https://developers.stellar.org/docs/networks/software-versions), and [Rust targets](https://doc.rust-lang.org/rustup/concepts/components.html).

## D-010: GitHub Pages routing and action pins

**Decision:** Set Vite `base` from `VITE_BASE_PATH`, use the same value as React Router’s basename, and build with `/fidara-network/` for the repository Pages URL. Use the official Pages actions pinned to the resolved tag commit SHAs in `.github/workflows/pages.yml`.

**Official sources:** [Vite shared options](https://vite.dev/config/shared-options#base), [GitHub Pages custom workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages), [configure-pages](https://github.com/actions/configure-pages), [upload-pages-artifact](https://github.com/actions/upload-pages-artifact), and [deploy-pages](https://github.com/actions/deploy-pages).
