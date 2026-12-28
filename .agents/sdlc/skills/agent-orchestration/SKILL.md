---
name: agent-orchestration
description: Partition a change into roles, dependencies and independent review when several work streams or a separation of duties would improve delivery.
---

# Coordinate roles and evidence

**Inputs** — Scoped result, decision boundaries, work dependencies, resource limits, available agents, permissions and required review independence.

## Method

1. Use one session by default. Separate responsibilities conceptually into discovery, specification challenge, design, implementation, verification and delivery. Select only the roles whose outputs change the decision.
2. Draw dependencies between outputs. Parallelize only independent work. Assign a single writer per shared artifact and designate an integrator. Prefer isolated workspaces for concurrent edits when available.
3. Before any actual delegation check that it is authorized and supported. Give each assignment a goal, input revisions, allowed actions and paths, exclusions, evidence requirements, limits and stop condition. Keep a required reviewer independent of the author.
4. Resolve conflicts against authoritative decisions and observable evidence. Inspect returned changes and reproduce material claims. A delegate's report alone cannot pass a gate.
5. Integrate in dependency order, rerun affected checks and record remaining blockers. If delegation is unavailable, perform allowed work sequentially and disclose any unmet independence requirement.

**Decision boundary** — This skill does not grant permission to spawn agents, share data, increase budgets or mutate external systems. Escalate irreconcilable business choices or missing required independence.

**Output** — Work W with role, input versions, output, authority, owner, dependencies, reviewer, status, evidence and integration result.

**Exit check** — Every accepted contribution has a responsible integrator and verifiable output. No two writers silently overwrite each other, and required independence is accounted for.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
