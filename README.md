# TankCore

TankCore is a private, event-driven platform for quantitative trading research. Its decision process borrows from credit underwriting. A candidate can look promising at the scoring stage and still be turned down when a risk check considers how much capacity is already committed.

## Follow a simulated order

```mermaid
flowchart TD
    A["Market observation"] --> B["Eligibility and scoring"]
    B --> C["Risk review and sizing"]
    C -->|Cleared| D["Reserve capacity"]
    D --> E["Simulate execution"]
    E --> F["Reconcile fill updates"]
```

A candidate that clears the checks gets a proposed size. Before execution, the risk ledger reserves capacity for the order so a second candidate cannot spend the same allocation. The shadow execution adapter produces a synthetic fill and an order update. The ledger matches the update to its reservation and records how much has filled. This lets researchers trace a decision through to its simulated outcome.

## Two ways to study a decision

| Workflow | What drives it | What a researcher can examine |
| --- | --- | --- |
| Historical replay | Recorded market bars are read in time order. The simulated broker timestamps fills using the replay clock. | Replay the same observations with the same assumptions and compare where candidates were accepted or rejected. |
| Shadow execution | As new market observations arrive, the shadow adapter simulates fills and emits order updates. | Follow a candidate through the decision checks and see how the execution service accounts for its synthetic fill. |

The two workflows answer different questions. Replay lets a researcher return to a particular sequence of observations. Shadow execution exercises the event path as observations arrive. In both, the fill is a model of execution.

TankCore was built with the [FishTank agent platform](https://github.com/GuppitusMaximus/fish-tank).
