---
name: acceptance-design
description: Define the observable contract for accepting an increment or challenge incomplete criteria before deriving implementation tests.
---

# Design independent acceptance examples

**Inputs** — Intent, scope, current decisions, rules, quality constraints, risks and expected evaluators.

## Method

1. Start from the user outcome without using the current implementation as the answer key. Select representative examples and a meaningful counterexample for each critical rule.
2. Give each example a known starting state, precise stimulus, expected observation and prohibited effects. Include actor, timing and environment where they change the result. Name what must remain unchanged after a failure.
3. Use equivalence classes or a decision table when conditions interact. Check boundaries, duplicates, ordering, cancellation and authorization differences when relevant. Avoid multiplying cases with identical evidence value.
4. Assign a method and evaluator. Separate machine checks from owner judgment or user observation. For subjective outcomes, write a concrete task and a rubric before observing the result.
5. Check coverage in both directions. Flag untestable promises, missing rules and examples that encode unapproved choices. Preserve the baseline independently of future implementations.

**Decision boundary** — AI derives cases. The owner resolves disputed business outcomes. A passing implementation cannot retroactively set its own acceptance conditions.

**Output** — Acceptance AC records with source IDs, scenario, expected and forbidden effects, evaluator, method, required environment and agreement status.

**Exit check** — A second evaluator can determine what counts as success. Every material obligation is covered or explicitly blocked before relying on its acceptance.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
