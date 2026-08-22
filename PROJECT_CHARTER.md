# OpsRisk Project Charter

## Status

Week 0 draft. Session 1 was frozen on 2026-08-22. Later sessions may revise these decisions through `DECISION_LOG.md`.

## Operational problem statement

> For each approved customer order, at the moment of order approval, use the order and customer information available at that point to estimate its risk of late delivery under normal processing, so that an order manager can decide whether to upgrade it to priority fulfilment or retain it in normal processing.

The statement is frozen as the Session 1 working contract, not as proof that its assumptions are true.

## User, decision, and action

- **Primary user:** Order manager.
- **Decision:** `approved_priority` or `retained_normal`.
- **Intervention:** The fulfilment team moves an approved order into an earlier picking-and-packing queue.
- **Audit trail:** Order, disposition, actor, disposition timestamp, and subsequent queue-assignment change.
- **Timing:** Feature cutoff at approval; warning delivered within one hour. Normal picking reportedly begins about 24 hours after approval.
- **Capacity:** At most 50 orders per day enter proactive handling, provisionally.

The single-gate workflow assumes the manager can authorize priority-fulfilment spend. Documented authority and system permission are deployment preconditions; otherwise a two-gate workflow must be reconsidered.

## Intended value and costs

- **Primary value and missed-order cost:** Verified delivery-guarantee shipping-refund amount.
- **Unnecessary-review cost:** Review duration multiplied by loaded hourly wage.
- **Measurement limits:** The refund identifier is unverified. Open-to-disposition time measures elapsed case time, not active labor time.

The causal chain from warning to priority handling to reduced lateness and refunds remains a hypothesis.

## First-release scope

The only intervention is priority fulfilment. The first release excludes carrier upgrades or changes, inventory repositioning, split fulfilment, expedited procurement or restocking, reshipment, substitution, and delivery-date renegotiation.

Week 0 also excludes data downloading, model training or tuning, API or dashboard development, and empirical performance claims.

## Constraints

- Use only values available by the exact approval timestamp, even if warning delivery occurs later.
- Do not use final test results repeatedly for development.
- Treat target leakage, temporal leakage, selection bias, unit-of-analysis errors, and unmeasurable claims as explicit review items.
- Do not treat project-owner-reported capabilities as independently verified facts.

## Open issues

See the tagged register in `DECISION_LOG.md`. Load-bearing issues include target definition, point-in-time data reconstruction, the risk-versus-treatment-effect relevance gap, priority-queue verification and effectiveness, manager authority, capacity, timing, refund coverage, and governance.

