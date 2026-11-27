# Experiment: [Name]

**Author:** _[Name]_ | **Date:** _[Date]_ | **Status:** Design / Running / Complete

## Hypothesis
> "If we [change], then [metric] will [improve/increase/decrease] by [amount], because [reasoning]."

## Metric to Move
- **Primary:** _[Metric + expected change]_
- **Guardrail:** _[Metric that must NOT regress]_

## Test Design
- **Type:** A/B test / Feature flag / Holdout group / Other
- **Control:** _[What users see today]_
- **Variant:** _[What the test group sees]_
- **Allocation:** _[X% control / Y% variant]_
- **Targeting:** _[All users / segment / geo / platform]_

## Sample Size & Duration
- **Required sample:** _[N per variant]_
- **Estimated duration:** _[X days/weeks]_
- **Significance level:** p < 0.05
- **MDE (Minimum Detectable Effect):** _[X%]_

## Success Criteria
> This experiment is a SUCCESS if: _[specific, measurable criteria]_
> This experiment is a FAILURE if: _[specific criteria]_
> This experiment is INCONCLUSIVE if: _[criteria for extending or redesigning]_

## Rollback Plan
_If things go wrong: [how to revert and when to trigger it]_

## Results (Fill After Completion)
| Metric | Control | Variant | Difference | p-value |
|--------|---------|---------|-----------|---------|
| | | | | |

## Decision
- [ ] Ship to 100%
- [ ] Iterate and retest
- [ ] Kill it
- **Rationale:** ___
