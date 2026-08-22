# Prediction Specification

## Status

Week 0 draft. Session 1 decisions are frozen; target and population details remain unresolved.

## Prediction contract

| Element | Current specification | Status |
|---|---|---|
| Unit of analysis | One approved customer order | Provisional decision; grain must be verified for split orders |
| Prediction event | Exact order-approval timestamp | Provisional decision; timestamp reliability unverified |
| Feature cutoff | Information available to the system by approval | Frozen rule; reconstructability unverified |
| Warning deadline | Within one hour after approval | Provisional decision |
| Eligible population | Approved customer orders | Incomplete; business and exceptional-order boundaries TBD |
| Baseline regime | Normal processing | Definition and historical identifiability TBD |
| Target | Late delivery under normal processing | Provisional; operational definition TBD |
| Output | Estimated late-delivery risk | Provisional decision; relevance to action unresolved |
| Decision recipient | Order manager | Provisional decision |
| Decision | `approved_priority` or `retained_normal` | Provisional single-gate workflow |
| Intervention | Earlier picking-and-packing queue | Reported capability pending verification |
| Alert budget | At most 50 proactive orders per day | Provisional decision pending capacity study |

## Target definition questions

- Which approval, promised-delivery, and actual-delivery timestamps are authoritative?
- Does delivery on the promised date count as on time?
- How are time zones and date-only estimates handled?
- How are split orders, cancellations, returns, failed attempts, lost shipments, and unresolved orders handled?
- When is an outcome mature enough to label?
- Can normal processing be isolated from historical expedited treatment?

## Point-in-time guardrail

An event recorded after approval is future information relative to this prediction contract, even when the warning is delivered within one hour. Event time and system-availability time must both be checked.

## Decision-relevance issue

The proposed model estimates baseline risk $p_0(x)$. The simplified economic rule for intervention depends on the treatment effect $\tau(x)$, not risk alone. Whether $p_0(x)$ is a useful input for the priority decision is unresolved.

## Population checks

- Define product, channel, geography, and exceptional-order scope.
- Verify that an order is the correct grain rather than shipment, package, or line item.
- Do not exclude unresolved or undelivered orders using future information.
- Keep the unit consistent across labels, features, splits, actions, and metrics.
