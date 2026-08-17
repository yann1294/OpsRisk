# OpsRisk Project Charter

## Status

Week 0 draft. No project decisions are frozen unless they also appear in `DECISION_LOG.md`.

## Provisional objective

Given only information available when an e-commerce order is approved, predict whether it will be delivered after its estimated delivery date.

Classification: **provisional statement supplied by the project owner**, not yet a frozen specification.

## Intended value

To be established. The charter must eventually identify:

- who acts on a prediction;
- what action they can take;
- when they must act;
- the benefit of a useful warning;
- the cost of false positives and false negatives.

## Scope

### In scope during Week 0

- Define the decision context, prediction unit, prediction time, target, and eligible population.
- Establish feature-availability rules and leakage checks.
- Establish validation, test-set, metric, and baseline plans.
- Record assumptions, hypotheses, decisions, and unresolved questions.

### Out of scope during Week 0

- Downloading data.
- Training or tuning models.
- Building an API or dashboard.
- Reporting empirical performance.

## Success criteria

Not yet decided. Success criteria must be measurable and must separate model performance from business impact.

## Constraints and risks

- Only information genuinely available at the prediction time may be used.
- Development must not repeatedly consult the final test set.
- Target leakage, temporal leakage, selection bias, and unit-of-analysis errors require explicit review.
- Claims that cannot be measured must remain hypotheses rather than conclusions.

## Open questions

- What operational decision will the prediction support?
- Who owns that decision?
- What intervention is feasible at order approval time?
- What population, geography, business channel, and time period are in scope?
- What constraints determine whether the project is useful?

