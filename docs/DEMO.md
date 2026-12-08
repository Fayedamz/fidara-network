# Testnet Demo

The demo uses three throwaway Testnet identities: `learner`, `mentor`, and `recipient`. The stake token is the native asset contract `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC`. Each plan has three milestones and a total stake of `300` stroops, so each milestone share is `100`.

## Plan A — accepted and milestone 1 verified

The real create command returned plan id `0` and transaction `417a833f7723ea8708f2d8c29956501636d77cdc1861a488d4736c452830b6d4`.

```text
Created ... plan_id: 0 ... stake: "300", deadline: 6337588
```

The real walkthrough used these commands:

```bash
stellar contract invoke --id CCJGJV55DY2DPPOUXFNFONH75EMXZ2BIJ4QBRIXSNEI5XXUWUPQ3CR5V --source-account mentor --network testnet --send=yes -- accept_plan --plan_id 0
# tx 3996334b56a0850a40bfda548aff4871b52fddf4a8e49a83639f59d3d29757a1

stellar contract invoke --id CCJGJV55DY2DPPOUXFNFONH75EMXZ2BIJ4QBRIXSNEI5XXUWUPQ3CR5V --source-account learner --network testnet --send=yes -- submit_milestone --plan_id 0 --index 0
# tx 07ca61bbaaed1f921091b1b90f2312b0a22317e82fc487522e363a83a490ad8b

stellar contract invoke --id CCJGJV55DY2DPPOUXFNFONH75EMXZ2BIJ4QBRIXSNEI5XXUWUPQ3CR5V --source-account mentor --network testnet --send=yes -- verify_milestone --plan_id 0 --index 0
# tx 95330928f032b67265e3e10f1a961391e92a1d5c8656a744a422a71cc95cf832
```

The final readback was:

```json
{"id":0,"status":"Active","milestones":[{"share":"100","status":"Verified","submitted_at":6137602},{"share":"100","status":"Pending","submitted_at":0},{"share":"100","status":"Pending","submitted_at":0}],"stake_amount":"300","milestone_count":3,"review_window_ledgers":17280,"deadline_ledger":6337588}
```

## Plan B — left awaiting mentor

The real create command returned plan id `1` and transaction `c3a0bbbaf236515abbd670a520c2943eccad47704c1395cc785b3756c8604adf`.

```text
Created ... plan_id: 1 ... stake: "300", deadline: 6437588
```

Its final readback was:

```json
{"id":1,"status":"AwaitingMentor","milestones":[{"share":"100","status":"Pending","submitted_at":0},{"share":"100","status":"Pending","submitted_at":0},{"share":"100","status":"Pending","submitted_at":0}],"stake_amount":"300","milestone_count":3,"review_window_ledgers":17280,"deadline_ledger":6437588}
```

The public UI can display these plans, but signing state-changing actions requires a connected Freighter wallet. The captured screenshots therefore document the disconnected state rather than pretending a wallet signature occurred in the browser.
