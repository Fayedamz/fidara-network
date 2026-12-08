# Testnet Deployment

This deployment is **v0.1, Stellar Testnet only, and not audited**. The identities are throwaway Testnet identities and are referred to only by their names below. Secret material is not recorded.

## Verified deployment

- Contract ID: `CCJGJV55DY2DPPOUXFNFONH75EMXZ2BIJ4QBRIXSNEI5XXUWUPQ3CR5V`
- Wasm hash: `25982d29fa923cd6fbed08237eaf46d45dd7dea097574658abc4d850a2bd0c49`
- Native asset contract ID: `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC`
- Network passphrase: `Test SDF Network ; September 2015`
- RPC URL: `https://soroban-testnet.stellar.org`
- Read-only simulation account: `GDAJKEDJS2YT2SZK6R3QVKNRA2DUUSC3ZF3NRWEGAHC32L5L42BJPLPV`
- Explorer: <https://stellar.expert/explorer/testnet/contract/CCJGJV55DY2DPPOUXFNFONH75EMXZ2BIJ4QBRIXSNEI5XXUWUPQ3CR5V>
- Deployment transaction: <https://stellar.expert/explorer/testnet/tx/48dcb2821ba20d9a831584f316cf0836668c4646485b7a6dee30c857dd827e3e>
- Wasm upload transaction: <https://stellar.expert/explorer/testnet/tx/25c9e4729bfaa71dba6fbf63b5131b2af9976f559f0b620841d81f56a06a8bcc>

## Commands used

```bash
stellar contract build
stellar contract id asset --asset native --network testnet
stellar contract deploy \
  --wasm target/wasm32v1-none/release/fidara.wasm \
  --source-account learner \
  --network testnet \
  --alias fidara_demo
```

The deployed build reported `10` exported functions and the Wasm hash above. No Mainnet deployment was attempted.
