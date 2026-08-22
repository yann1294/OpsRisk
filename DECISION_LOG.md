# Decision Log

## Rules

- Record decisions only after the project owner freezes a session.
- Preserve superseded decisions and link replacements.
- Keep reported facts, hypotheses, preconditions, and unresolved issues distinct from decisions.

## Frozen Session 1 decisions — 2026-08-22

### D-001 — Prediction-to-action contract

- **Status:** Active, provisional Week 0 decision
- **Decision:** For each approved customer order, use only information available at approval to estimate late-delivery risk under normal processing for an order manager's fulfilment-routing decision.
- **Consequence:** Unit, target, population, and historical normal-processing regime still require verification and definition.

### D-002 — Single-gate priority decision

- **Status:** Active, contingent decision
- **Decision:** The order manager records either `approved_priority` or `retained_normal`; `sent_to_review` has no decision meaning.
- **Intervention:** Approved orders enter an earlier picking-and-packing queue.
- **Revisit trigger:** If the manager lacks spending authority, reconsider a two-gate workflow and separate approval role.

### D-003 — Timing contract

- **Status:** Active, provisional Week 0 decision
- **Decision:** Feature cutoff is the exact approval timestamp; warning delivery is required within one hour.
- **Rationale:** Normal picking reportedly begins about 24 hours after approval, but intervention lead time is unknown.

### D-004 — Operating cap

- **Status:** Active, provisional Week 0 decision
- **Decision:** Send at most 50 orders per day into proactive handling.
- **Rationale:** Conservative end of a reported 50–75 range; no capacity evidence was inspected.

### D-005 — Value and cost measures

- **Status:** Active, contingent decision
- **Decision:** Use verified delivery-guarantee shipping-refund amount as the primary value and missed-order cost. Use review time times loaded wage as the unnecessary-review cost.
- **Limitations:** Refund identification is unverified. Open-to-disposition time is elapsed time, not confirmed active labor time.

### D-006 — First-release intervention boundary

- **Status:** Active
- **Decision:** Priority fulfilment is the only intervention. Exclude carrier changes, inventory repositioning, split fulfilment, expedited procurement, restocking, reshipment, substitution, and delivery-date renegotiation.

## Reported facts pending verification

- The order manager currently reviews approved orders, identifies exceptions, assigns them, and records ownership.
- Normal picking typically begins about 24 hours after approval.
- The fulfilment team can place selected orders in an earlier picking-and-packing queue.
- Estimated proactive-handling capacity is 50–75 orders per day; no supporting study was inspected.

## Hypotheses

- Approval-time information contains useful predictive signal.
- Priority fulfilment reduces lateness for some orders without unacceptable displacement harm.
- Prevented guarantee refunds exceed review, fulfilment, and displacement costs.
- A normal-processing risk estimate is useful for choosing priority treatment.

## Deployment preconditions

- Documented manager authority and matching OMS permission to approve priority spend.
- Defined per-order and daily spending limits.
- Auditable approval, prediction, disposition, queue-change, and outcome events.
- Permissible governance basis for customer information.

## Tagged unresolved-issue register

Owners are TBD; none are invented by this log.

1. **Hypothesis-to-test — $p_0$-vs-$\tau$ relevance gap:** The project estimates $p_0(x)$, the risk of lateness under normal processing, while the simplified economic decision rule $\tau(x)>C/V$ requires the intervention effect $\tau(x)$. The proposed project does not currently estimate $\tau(x)$. It remains unresolved whether a risk estimate is the right input for deciding which orders receive priority fulfilment.
2. **Fact-to-verify — priority-queue capability:** Independently verify that the queue exists, accepts post-approval routing, and logs changes.
3. **Hypothesis-to-test — priority effectiveness:** Test effects on selected orders and displacement harms to other orders.
4. **Decision-to-calibrate — workflow structure:** The single-gate workflow depends on manager authority; otherwise reconsider a two-gate workflow and `sent_to_review`.
5. **Precondition-to-satisfy — manager authority:** Establish policy, permission, per-order limit, and daily budget.
6. **Decision-to-calibrate — target:** Define lateness, authoritative timestamps, boundary rules, exceptional outcomes, and outcome maturity.
7. **Fact-to-verify — timestamp reliability:** Check revisions, repeated approvals, and backdating.
8. **Fact-to-verify — point-in-time reconstruction:** Confirm historical approval-time values can be recovered without later corrections.
9. **Decision-to-calibrate — timing:** Measure review and rerouting time, then validate the one-hour requirement.
10. **Decision-to-calibrate — capacity:** Validate the 50-order cap with staffing, handling-time, and queue-headroom evidence.
11. **Fact-to-verify — refund measurement:** Locate and validate the delivery-guarantee refund field or rule and report coverage.
12. **Fact-to-verify — review cost:** Determine whether active labor can be measured; elapsed time remains a proxy.
13. **Precondition-to-satisfy — governance:** Establish permissible use of each customer-information field.
14. **Hypothesis-to-test — baseline-risk estimability:** Determine whether historical normal processing is identifiable and adequately represented.
