# Fidara Network — Design Decisions

## D-001: Ledger close time and MIN_REVIEW_WINDOW_LEDGERS

**Source:** [Stellar Developer Docs — Ledgers](https://developers.stellar.org/docs/learn/fundamentals/stellar-data-structures/ledgers)
and the Stellar homepage: "Ledgers close in ~5 seconds."

**Decision:** One day ≈ 86 400 s ÷ 5 s/ledger = 17 280 ledgers.

`MIN_REVIEW_WINDOW_LEDGERS` is set to **17 280** (one day).

A learner cannot set a window so small that they can submit a milestone, wait a few
ledgers, and immediately call `claim_unreviewed` to recover stake with no mentor
involvement.

---

## D-002: AwaitingMentor plan status

**Problem:** The original design let the learner choose the review window unilaterally.
A learner could set `review_window_ledgers = 1`, submit, wait one ledger, and call
`claim_unreviewed` — recovering the full stake with no mentor involvement.

**Decision:** Plans start in `AwaitingMentor`. Milestone operations are blocked until the
mentor calls `accept_plan`, meaning the mentor has seen and agreed to the review window
and deadline. The learner can cancel while awaiting and receive a full refund.

**Why a separate `accept_plan` step?** It is the only way to establish that the named
mentor has seen the terms. Without it, a mentor could be named without their knowledge,
their silence would be misread as acceptance, and the only recourse would be the
learner's cancellation — which is weaker than explicit acceptance.

---

## D-003: Deadline and stake validation

**Problem:** `create_plan` did not validate `stake_amount` or `deadline_ledger`.

**Decision:**
- `stake_amount` must be > 0.
- `deadline_ledger` must be > `current_ledger + review_window_ledgers`, ensuring at least
  one full review window fits before the deadline.

---

## D-004: Public function count

After adding `accept_plan` and `cancel_plan`, the total is 10 public functions, within
the ≤ 12 limit.

---

## D-005: Events

**Source:** [Soroban SDK 30 migration guide — contract events](https://docs.rs/soroban-sdk/30.0.0/soroban_sdk/_migrating/v23_contractevent/index.html)
and [Soroban SDK 30 migration guide — event testing](https://docs.rs/soroban-sdk/30.0.0/soroban_sdk/_migrating/v25_event_testing/index.html).

**Decision:** soroban-sdk 30 uses typed `#[contractevent]` event definitions and
`Event::publish`. `Events::all()` returns `ContractEvents`; tests use its `events()`
accessor or compare typed event XDR. Static topics remain `fidara` and the action name.
The `created`, `released`, and `forfeited` events include the fields documented in
`AUTHORIZATION.md`.

---

## D-006: Rust toolchain and soroban-sdk version

**soroban-sdk version:** `=30.0.0` (exact pin).

**Reason:** The official software-version matrix lists Smart Contract Rust SDK `30.0.0`
for Protocol 30 Testnet, and the SDK release requires Stellar CLI 30 or newer. It is
pinned exactly to prevent silent upgrades across major or minor boundaries.

**Source:** [Stellar Developer Docs — Software Versions](https://developers.stellar.org/docs/networks/software-versions),
[crates.io — soroban-sdk 30.0.0](https://crates.io/crates/soroban-sdk/30.0.0),
and [rs-soroban-sdk v30.0.0 release](https://github.com/stellar/rs-soroban-sdk/releases/tag/v30.0.0).

**MSRV:** soroban-sdk 30.0.0 requires Rust `1.91.0`.

**Toolchain pin:** `rust-toolchain.toml` pins channel `1.93.0` and target `wasm32v1-none`.

**Build target:** `wasm32v1-none` (not `wasm32-unknown-unknown`).
Source: [crates.io — soroban-sdk](https://crates.io/crates/soroban-sdk).

**Build command:**
```bash
stellar contract build
```
This is the documented command for building Soroban contracts and is required for
soroban-sdk 30 contracts with Stellar CLI 30 or newer.

**Test command:** `cargo test` (using the `testutils` feature activated via dev-deps).

---

## D-007: Stellar CLI version

**Version:** `30.0.1` for Protocol 30 Testnet.
**Source:** [Stellar Developer Docs — Software Versions](https://developers.stellar.org/docs/networks/software-versions)
and [Stellar CLI v30.0.1 release](https://github.com/stellar/stellar-cli/releases/tag/v30.0.1).

**Install:** The official documentation recommends the prebuilt Stellar CLI GitHub
Action for GitHub Actions and the release installer for local macOS/Linux/WSL use.
Source: [Stellar Docs — Install the CLI](https://developers.stellar.org/docs/tools/cli/install-cli)
(and [stellar/stellar-cli](https://github.com/stellar/stellar-cli)).

---

## D-008: JavaScript/TypeScript dependencies

**@stellar/stellar-sdk:** `17.5.0` (exact).
Reason: the official npm package lists 17.5.0 as the current stable release.
Source: [npmjs.com — @stellar/stellar-sdk](https://www.npmjs.com/package/@stellar/stellar-sdk).

**@stellar/freighter-api:** `6.0.1` (exact).
Reason: the official npm package lists 6.0.1 as the current stable release.
Source: [npmjs.com — @stellar/freighter-api](https://www.npmjs.com/package/@stellar/freighter-api).

All other dependencies are pinned to exact versions for reproducible builds.
