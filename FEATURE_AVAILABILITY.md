# Feature Availability Register

## Status

Week 0 draft. This register establishes review fields; it does not approve any feature yet.

## Availability rule

A feature may be considered only when its value would have been available to the production prediction process at order approval time. Historical aggregates must use only records whose relevant events occurred before that time.

## Candidate-feature register

| Feature or family | Source | Event time | Available-to-system time | Known by approval? | Historical cutoff rule | Leakage risk | Decision |
|---|---|---|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD | TBD | TBD | Unreviewed |

## Required reviews

For each candidate, establish:

- the business meaning and data type;
- the source system and join key;
- the earliest reliable availability timestamp;
- whether the value can be revised after approval;
- whether missingness itself is known at prediction time;
- whether it directly or indirectly encodes delivery outcomes or later events;
- how historical aggregates avoid looking into the future;
- whether the feature would exist and behave similarly in production.

## Common leakage risks to test

- Actual shipment, carrier scan, delivery, cancellation, or return events.
- Revised promised dates produced after approval.
- Status fields overwritten in place without historical snapshots.
- Aggregates computed using future orders or outcomes.
- Fulfilment attributes assigned only after approval.
- Data exports whose contents reflect later corrections.

## Open questions

- What exact approval timestamp is stored?
- Are source tables event-versioned or overwritten?
- Can availability time be reconstructed independently of event time?
- Which candidate feature families are expected to exist at approval?

