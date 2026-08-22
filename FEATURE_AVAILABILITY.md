# Feature Availability Register

## Status

Week 0 draft. Session 1 fixed the information cutoff but approved no features.

## Availability rule

A feature may be considered only when its value was available to the production prediction process by the exact order-approval timestamp. The one-hour warning-delivery allowance does not extend this cutoff. Historical aggregates must use only prior events and outcomes available by that timestamp.

## Candidate-feature register

| Feature or family | Source | Event time | Available-to-system time | Known by approval? | Historical cutoff rule | Leakage risk | Decision |
|---|---|---|---|---|---|---|---|
| Order information | TBD | TBD | TBD | TBD | TBD | Post-approval revision | Unreviewed |
| Customer information | TBD | TBD | TBD | TBD | TBD | Privacy, consent, future aggregates | Unreviewed |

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
- whether customer information is permissible for this purpose.

## Common leakage risks to test

- Actual shipment, carrier scan, delivery, cancellation, or return events.
- Revised promised dates produced after approval.
- Status fields overwritten in place without historical snapshots.
- Aggregates computed using future orders or outcomes.
- Fulfilment attributes assigned only after approval.
- Data exports whose contents reflect later corrections.
- The post-prediction disposition and queue-change audit trail.

## Open questions

- What exact approval timestamp is stored?
- Are source tables event-versioned or overwritten?
- Can availability time be reconstructed independently of event time?
- Which candidate feature families are expected to exist at approval?
- Is approval time stable, unique, and free from backdating?
- Can historical values be reconstructed as they appeared at approval?
- What governance rule permits each proposed customer feature?

## Workflow fields excluded from prediction

`flag_status`, flag-open time, disposition time, actor, and post-flag queue changes are evaluation and operations records created after prediction. They must not be approval-time features.

