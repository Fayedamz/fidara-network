# How Fidara Works

Fidara is a testnet-only commitment contract for learning milestones. The **learner** deposits a token stake and names a **mentor** and **forfeit recipient**. The learner and mentor must be different, and the mentor and forfeit recipient must be different. The mentor never receives stake.

A plan begins as `AwaitingMentor`. The mentor must explicitly accept the deadline and review window before milestone work starts. The learner can cancel during this state for a full refund. After acceptance, the plan is `Active`. The learner submits each milestone, and the mentor either verifies it, paying that milestone’s share to the learner, or rejects it so the learner can resubmit. If the mentor stays silent past the review window, anyone can claim the submitted share for the learner. If a pending milestone misses the plan deadline, anyone can forfeit its share to the forfeit recipient. When all milestones are `Verified` or `Forfeited`, the plan is `Completed`.

```mermaid
stateDiagram-v2
    [*] --> AwaitingMentor: learner creates plan
    AwaitingMentor --> Active: mentor accepts
    AwaitingMentor --> Cancelled: learner cancels
    Active --> Completed: all milestones terminal
    Active --> Active: learner submits Pending milestone
    Active --> Active: mentor rejects Submitted milestone
    Active --> Active: mentor verifies Submitted milestone
    Active --> Active: anyone claims after review window
    Active --> Active: anyone forfeits after deadline
    Completed --> [*]
    Cancelled --> [*]

    state Active {
        [*] --> Pending
        Pending --> Submitted: learner submits
        Submitted --> Verified: mentor verifies
        Submitted --> Pending: mentor rejects
        Submitted --> Verified: anyone claims after review window
        Pending --> Forfeited: anyone forfeits after deadline
        Verified --> [*]
        Forfeited --> [*]
    }
```

The diagram matches the state and caller rules in [docs/ROLES.md](ROLES.md). A wallet is required only for actions that change state; read-only plan lookup can be simulated through the public Testnet RPC.
