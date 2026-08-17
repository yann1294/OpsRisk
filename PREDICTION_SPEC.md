# Prediction Specification

## Status

Week 0 draft. Fields marked **TBD** are unresolved and must not be treated as decisions.

## Prediction contract

| Element | Current specification | Status |
|---|---|---|
| Unit of analysis | One e-commerce order, provisionally | Assumption; TBD |
| Prediction event | Order approval | Provisional objective; exact timestamp TBD |
| Eligible population | TBD | Unresolved |
| Prediction horizon | Until delivery outcome can be determined | Incomplete; TBD |
| Target | Delivered after estimated delivery date | Provisional; operational definition TBD |
| Positive class | Late delivery | Provisional; boundary rule TBD |
| Output | Risk estimate or class decision | TBD |
| Decision recipient | TBD | Unresolved |
| Supported action | TBD | Unresolved |

## Target definition questions

- Which timestamp represents actual delivery?
- Which estimated date is authoritative: the estimate known at approval or a later revision?
- Does delivery on the estimated date count as on time?
- How are time zones and date-only estimates handled?
- How are cancellations, returns, failed attempts, lost shipments, and undelivered orders handled?
- When is an outcome mature enough to label?
- Can an order contain multiple items, sellers, packages, or delivery dates?

## Leakage guardrail

For a prediction made at order approval time, a candidate feature is eligible only if its value was available to the prediction system by that time. Event time and database ingestion time may differ; both must be checked.

## Population and selection checks

- Define which approved orders enter the denominator.
- Explain any exclusions and whether they depend on future information.
- Check whether requiring an observed delivery outcome selects an unrepresentative subset.
- Keep the unit of analysis consistent across labels, features, splits, and metrics.

