---
name: quality-gates
description: Evaluate a procedure step, handoff, implementation or release against required evidence. Apply before declaring an outcome ready.
---

# Decide whether work can advance

**Inputs** — Current step and exit condition in the [procedure](../../PROCEDURE.md), approved scope, applicable project checks, risk, revision, evidence and authority.

## Method

1. List only the obligations relevant to this transition. Distinguish required conditions from optional improvements. For discovery, a faithful record of unknowns can be enough. For delivery, require actual evidence for the candidate and environment.
2. Check each source, revision, evaluator, method, result and limitation. Reject stale or unrelated results. Mark each obligation passed, failed, blocked or unrun. Explain any inapplicable condition.
3. Advance only when all required conditions for this scope are supported. Continue an independently safe subset if possible. Route missing facts to discovery, disputed policy to decision, weak criteria to specification, defects to implementation and missing permission to its owner.
4. After a correction rerun affected checks and evaluate the new evidence. Stop repeated attempts that produce no new information. Preserve a minimal reproduction and next action.
5. Report the precise state reached. Distinguish product acceptance, technical readiness, permission to act, actual release and observed operation.

**Decision boundary** — AI evaluates evidence and reports gaps. It cannot waive binding rules, substitute for required human judgment or count a passed check as deployment permission.

**Output** — A transition decision with scope, step, required evidence, actual status, residual risks, blocker or next action. Use a short statement for routine transitions.

**Exit check** — Each decision to advance is supported by relevant evidence. A failed gate names the affected work and a concrete recovery path.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
