---
name: quality-requirements
description: Specify performance, accessibility, reliability, privacy, maintainability or other quality constraints that influence design or acceptance.
---

# Make quality constraints verifiable

**Inputs** — User outcome, operating conditions, relevant standards supplied by the project, incident history, current measurements and risk tolerance.

## Method

1. Identify likely harm even when functional behavior succeeds. Prioritize a small set of relevant scenarios, such as a slow path under concurrent load, loss of a dependency or inability to use a keyboard.
2. For each scenario state the source of stimulus, environment, load or data size, affected operation, expected response and how to assess it. Describe the measurement window, distribution or qualitative rubric.
3. Locate a binding threshold in existing commitments or measure a baseline. Label an unapproved target as proposed. When a threshold is missing, show the consequences of candidate choices instead of inventing a service promise.
4. Design a reproducible check including setup, representative data, instrumentation and potential confounders. Link to the affected architectural decisions, acceptance examples and production signals.

**Decision boundary** — AI can choose measurement methods and propose budgets. The owner resolves user-facing promises, cost trade-offs and residual risk. Record environment limits.

**Output** — Quality QR with scenario, source, target or rubric, baseline, environment, method, owner, dependencies and status.

**Exit check** — A reviewer can distinguish a pass from a failure or an inconclusive run under defined conditions. Keep unmet material targets visible.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
