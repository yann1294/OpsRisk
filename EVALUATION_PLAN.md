# Evaluation Plan

## Status

Week 0 draft. No metric, threshold, split date, or acceptance criterion has been selected.

## Evaluation principle

Evaluation must imitate predicting future eligible orders using only information available at each order's prediction time.

## Data partition plan

TBD. The plan must specify:

- chronological development, validation, and final test periods;
- outcome-maturity gaps where needed;
- treatment of repeated customers, sellers, products, and other related entities;
- handling of operational or data-regime changes;
- a final test set that remains untouched until development choices are complete.

The final test set may be used once for the agreed final assessment. A disappointing result does not authorize iterative tuning against it.

## Baselines

TBD. At minimum, candidates should include a prevalence-based baseline and a simple operational or interpretable baseline, if one can be defined without leakage.

## Metrics and operating point

TBD. Selection must follow the decision context and relative error costs rather than convenience. The plan should distinguish:

- ranking or probability-quality metrics;
- threshold-dependent decision metrics;
- calibration;
- performance at an operationally feasible alert volume.

Session 1 set a provisional operating constraint of at most 50 proactive orders per day. Evaluation must report performance at this alert budget; the cap remains subject to a capacity study.

## Operational value measures

- Primary benefit and missed-order cost: verified delivery-guarantee shipping-refund amount.
- Unnecessary-review cost: review duration multiplied by loaded hourly wage.
- Open-to-disposition time is only an elapsed-time proxy unless active work can be instrumented.
- Missing refund identifiers must be reported as unavailable coverage, not silently treated as zero.

No numerical cost, intervention effect, or acceptance threshold has been established.

## Prediction-to-decision validity

The model is proposed to estimate normal-processing risk $p_0(x)$, while the simplified economic action rule depends on the priority-treatment effect $\tau(x)$. Evaluation must not claim intervention value from predictive discrimination alone. The relevance of risk to the action policy and the causal effect of priority handling require separate evidence.

## Slice and robustness analysis

Candidate slices are TBD. Any chosen slice must be sufficiently supported and relevant to deployment, such as time period, geography, seller, fulfilment mode, or order characteristics.

## Uncertainty and comparison

TBD. Specify uncertainty intervals, the comparison protocol, and what magnitude of improvement is practically meaningful before examining final test results.

## Acceptance criteria

Unresolved. Criteria must be measurable, agreed before final testing, and include both model and operational requirements where appropriate.

## Evaluation threats

- Temporal leakage from random splitting or future-derived features.
- Selection bias from excluding unresolved or undelivered orders.
- Duplicate or related units crossing partitions.
- Distribution shifts hidden by aggregate metrics.
- Threshold tuning or repeated model selection on the final test set.
- Treating an on-time prioritized order as a false alarm when priority handling may have changed its outcome.
- Ignoring lateness displaced onto non-prioritized orders by the priority queue.
