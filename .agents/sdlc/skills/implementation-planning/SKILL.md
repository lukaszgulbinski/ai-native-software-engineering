---
name: implementation-planning
description: Sequence implementation work when changes interact across components, roles, data versions or delivery stages.
---

# Plan a small executable change

**Inputs** — Approved scope, behavioral examples, quality and architecture constraints, change impact, repository conventions and available checks.

## Method

1. Trace one user outcome through the affected layers. Identify the minimum code, tests, configuration and data changes that demonstrate it. Split around independently verifiable behavior.
2. Map dependencies and safe ordering, including coexistence of versions, migrations and feature switches. Identify cycles that require a temporary adapter or a decision before coding.
3. For each increment assign affected paths, inputs, expected result, acceptance IDs, verification command or manual check, rollback path and stop condition. Group work sharing mutable state under a single writer.
4. Start with the highest unresolved risk or smallest failing check. Reuse existing build and test commands. Mark unavailable environments, external side effects and permissions before relying on them.
5. Replan only affected increments when new evidence changes scope. A short in-session sequence is sufficient for a small fix.

**Decision boundary** — AI chooses sequencing and technical decomposition. Escalate changes to the deliverable, costly commitments or required external actions outside the granted scope.

**Output** — Work W with dependency order, increment boundaries, files or components, decision points, owners, checks, integration and recovery order.

**Exit check** — The first increment is executable with known inputs. Later increments have explicit prerequisites and no hidden irreversible action.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
