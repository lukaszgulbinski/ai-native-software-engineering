---
name: architecture-design
description: Evaluate architecture, technology, data ownership, integration contracts or migrations when a change has lasting design consequences.
---

# Choose a design under constraints

**Inputs** — Scoped behavior, invariants, quality constraints, existing topology, dependency policies, interfaces and operational limits.

## Method

1. Trace a representative request through the current system. Locate trust, transaction and failure boundaries, authoritative data and any external commitment. Identify the smallest design that could satisfy the new obligations.
2. Compare that design with a credible alternative, including extending an existing component. Evaluate observable qualities, failure isolation, operability, change cost, lock-in, migration and team constraints. Explain which evidence could reverse the choice.
3. Define responsibilities and interfaces. Cover version skew, partial failure, retries, consistency and recovery where applicable. Make conflicting ownership or assumptions explicit.
4. For a difficult-to-reverse choice, use targeted feasibility evidence before commitment. Sequence compatibility, data migration, verification, rollback or forward recovery and eventual cleanup.
5. Record an architectural decision and link it to the relevant rule, quality target and checks. Update only the views needed for another implementer to understand boundaries.

**Decision boundary** — Choose technology within delegated constraints. Seek authority before introducing a material cost, external data transfer, incompatible commitment or irreversible change.

**Output** — ADR with context, alternatives, decision, evidence, consequences, revisit trigger, boundary sketch, affected contracts and migration plan where needed.

**Exit check** — Trace a success and relevant failure across components. Each material quality constraint has a credible verification path and a recovery owner.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
