---
name: exploratory-prototyping
description: Use a small mock, executable example or spike when discussion cannot cheaply distinguish design alternatives or establish feasibility.
---

# Resolve a question with a disposable prototype

**Inputs** — One uncertainty, competing answers, representative scenario, allowed tools and time or cost limit.

## Method

1. State the exact decision the prototype informs and what observable result would change the recommendation. Choose a sketch for comprehension, a runnable slice for behavior or a measurement for feasibility.
2. Isolate it from production assets and data. Use synthetic fixtures. Hold unrelated variables constant and vary only the disputed assumption. Identify mocked dependencies and unavailable conditions.
3. Run the smallest useful comparison. For a usability question, observe the actual participant attempt the task if available. Preserve hesitation, errors and unsolicited feedback separately from interpretation.
4. Summarize the result, limitations and the decision still required. Label code disposable. Reuse in production requires the normal design, implementation and verification steps.

**Decision boundary** — AI chooses reversible prototype techniques within scope. Obtain permission for consequential external effects. Only the owner can settle a preference that the evidence leaves open.

**Output** — Prototype reference with question, options, fixtures, method, result, limits, disposition and next decision.

**Exit check** — Stop at the evidence threshold or agreed budget. Record inconclusive results honestly and do not infer product acceptance from a successful demonstration.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
