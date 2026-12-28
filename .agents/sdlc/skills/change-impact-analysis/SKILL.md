---
name: change-impact-analysis
description: Trace an existing product change, defect or incident to affected contracts, decisions, checks and release risks before editing.
---

# Find the impact of a proposed change

**Inputs** — Proposed delta, current baseline, authoritative rules, dependency links, code, tests, supported consumers and operational findings.

## Method

1. Describe current and desired outcomes for the same example. Determine whether the request restores agreed behavior, changes an agreement, narrows support or preserves behavior during a refactor.
2. Trace backward to intent and decisions, then forward through domain states, interfaces, persisted data, permissions, UI, jobs, tests, documents and operational commitments. Search actual references for missing or stale links.
3. For each affected item classify direct, indirect, unaffected with evidence, or unknown. Check old and new consumers, in-flight work, cached representations and historical records where relevant.
4. Identify invalidated evidence, compatibility risks and the smallest regression set. Note any data conversion, rollout order or recovery concern.
5. Choose the earliest affected step. Changed goal goes to 1, scope to 2, domain to 3, choice to 4, obligation to 5, implementation defect to 6 and operational action to 7.

**Decision boundary** — AI computes impact and proposes a route. Owners decide material changes to commitments, data treatment or compatibility. Analysis alone grants no edit or deployment permission.

**Output** — Impact note with before and after example, affected IDs and paths, dependency reasoning, at-risk users, unknowns, invalidated checks, recovery and recommended entry step.

**Exit check** — The proposed route covers direct and indirect effects, names remaining blind spots and does not rely on stale evidence.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
