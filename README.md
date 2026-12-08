# Fidara Network v0.1

> **Testnet only. Not audited. Do not use with real funds.**

Commitment contracts for learning on Stellar. A learner stakes tokens against milestones and the mentor must accept the plan before it starts. The mentor never receives stake.

## Demo

Live demo: https://Fayedamz.github.io/fidara-network/

To interact with the demo:** install the Freighter wallet extension, switch it to Testnet, fund the account with the testnet friendbot, then connect it in the app. The screenshots above were captured without a wallet connected.

The demo uses this deployed Fidara contract on Stellar Testnet:

- Contract: `CCJGJV55DY2DPPOUXFNFONH75EMXZ2BIJ4QBRIXSNEI5XXUWUPQ3CR5V`
- Native asset stake token: `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC`
- Plan A: `0` — mentor accepted, learner submitted milestone 1, mentor verified it.
- Plan B: `1` — left awaiting mentor acceptance.

The browser can read these plans through the public Testnet RPC. A connected Freighter wallet is required to sign state-changing actions. The screenshots below intentionally show the disconnected wallet state where a browser signature cannot be captured here.

![Create plan page](docs/images/create-plan.png)

![Learner dashboard](docs/images/learner-dashboard.png)

![Mentor invitation page](docs/images/mentor-invitation.png)

See [docs/DEMO.md](docs/DEMO.md) for the real commands, transaction hashes, readbacks, and identity names. See [docs/DEPLOYMENTS.md](docs/DEPLOYMENTS.md) for the Wasm hash, network passphrase, RPC URL, and explorer links.

## How it works

A learner creates a plan and deposits stake. The named mentor must accept before milestone work begins. The learner submits work, the mentor verifies or rejects it, and the contract pays only the learner or the forfeit recipient. A silent mentor cannot trap a submitted share because anyone can claim it after the review window. Read the plain-language guide in [docs/HOW_IT_WORKS.md](docs/HOW_IT_WORKS.md) and the full role/state reference in [docs/ROLES.md](docs/ROLES.md).

## Verified toolchain

- Rust `1.93.0` with `wasm32v1-none`
- Stellar CLI `30.0.1`
- Node.js `26.14.0`, npm `11.21.3`
- Soroban SDK `30.0.0`

Official setup and command references are linked in [docs/DECISIONS.md](docs/DECISIONS.md).

## Checks

```bash
cd contracts
cargo fmt --check
cargo clippy --locked -- -D warnings
cargo test --locked
stellar contract build

cd ../webapp
npm ci
npx tsc --noEmit
npm test
npm run build
```

The verified result is 70 Rust tests passed, 52 web tests passed, and a successful production build. The build output reports 10 exported contract functions and the deployed Wasm hash recorded in [docs/DEPLOYMENTS.md](docs/DEPLOYMENTS.md).

## Project structure

- `contracts/fidara/` — Soroban smart contract and Rust tests.
- `webapp/` — React, Vite, TypeScript, Stellar SDK, and Freighter integration.
- `docs/` — roles, authorization, limitations, architecture, deployment, and demo records.
- `.github/workflows/pages.yml` — hash-pinned GitHub Pages build and deployment workflow.

## Limitations

This is v0.1, Testnet only, and not audited. Deadlines are ledger-based and displayed dates are approximate. Plans need periodic `extend_plan` calls to remain readable past the configured TTL. See [docs/LIMITATIONS.md](docs/LIMITATIONS.md).
