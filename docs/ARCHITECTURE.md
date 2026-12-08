# Architecture

Fidara has a static React/Vite web app and a Soroban contract on Stellar Testnet. The app does not run a backend. It reads plan state through the Soroban RPC and builds transactions with the Stellar SDK. Freighter signs transactions in the user’s wallet; the app then submits the signed transaction to the RPC and polls for the result.

```mermaid
flowchart LR
    User[User] --> Web[React + Vite web app]
    Web --> SDK[@stellar/stellar-sdk]
    Web --> Wallet[Freighter wallet]
    SDK --> RPC[Stellar Soroban RPC<br/>soroban-testnet.stellar.org]
    Wallet -->|signs XDR| Web
    RPC --> Contract[Fidara Soroban contract]
    Contract --> Token[Native Asset Contract<br/>XLM on Testnet]
```

The contract owns plan state and the deposited stake. `create_plan` transfers stake from the learner to the contract. `accept_plan` enables milestone operations. Verification transfers a milestone share to the learner; forfeiture transfers a share to the named forfeit recipient. Contract events describe state transitions and are available from Testnet infrastructure for inspection.

The app is guarded by `VITE_NETWORK=testnet`. Public deployment values are injected through environment variables, and GitHub Pages serves the compiled static files under `/fidara-network/`.
