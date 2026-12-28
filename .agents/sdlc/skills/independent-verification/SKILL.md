---
name: independent-verification
description: Challenge a product change independently of its author's conclusions or review an existing implementation without modifying it.
---

# Evaluate a candidate against its obligations

**Inputs** — Accepted criteria and decisions, candidate revision or diff, applicable environment, risk and required degree of independence.

## Method

1. Derive expected observations and at least one discriminating case from accepted sources before relying on implementation claims. Identify which checks need a separate reviewer or independent system.
2. Confirm which revision and environment are being assessed. Reproduce relevant checks and inspect externally visible behavior, including a failure path and affected regressions. Use held-back cases only within the authorized review.
3. Compare actual effects with each obligation. Inspect the diff for weak assertions, unexpected scope, changed test data, hidden skips or untested compatibility assumptions.
4. For each discrepancy give evidence, reproduction, user impact and likely category. Route defects to implementation, unclear outcomes to specification and invalid setup to the environment owner.
5. Report passes, failures, unavailable checks, remaining risk and independence achieved. Reverify affected obligations after a fix on the new revision.

**Decision boundary** — Do not edit the candidate in a review-only task. Never claim a separate reviewer when the author performed a second pass. Required independence remains pending if unavailable.

**Output** — Review evidence E with source and candidate versions, evaluator, method, actual observations, findings with locations, limits and recommended disposition.

**Exit check** — Each material conclusion is reproducible or explicitly qualified. Unresolved required checks block the corresponding readiness claim.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
