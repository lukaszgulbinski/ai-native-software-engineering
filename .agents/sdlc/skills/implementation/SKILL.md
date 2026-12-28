---
name: implementation
description: Make authorized code, schema or configuration changes against accepted behavior. Use for feature work, fixes or bounded refactoring.
---

# Implement one bounded increment

**Inputs** — Requested change, current working state, applicable rules, selected tests, design constraints and any work plan.

## Method

1. Inspect relevant code, repository instructions and local changes. Trace the existing execution path. Preserve unrelated edits and record any pre-existing failure relevant to the task.
2. Reproduce the gap or demonstrate the desired invariant where feasible. For a refactor, capture existing observable behavior before changing internals.
3. Modify the smallest coherent path. Reuse existing conventions, enforce invariants at authoritative boundaries and handle failures without partial unauthorized effects. Keep compatibility during staged changes.
4. Run targeted checks, then relevant integration, build, static and regression checks. Inspect the final diff for unrelated files, generated artifacts, private data and behavior that tests may miss.
5. Classify failures before changing code or tests. Repair the underlying cause and repeat dependent checks. If an accepted rule is wrong, return it for a decision. If progress stalls, preserve a minimal reproducible case.

**Decision boundary** — AI owns implementation details within constraints. Stay within the requested change. Deployment and destructive migrations require their own authorization.

**Output** — Versioned change or precise diff, related tests and documentation, evidence E with commands and results, unresolved limits and review handoff.

**Exit check** — The scoped behavior is implemented or a specific blocker is recorded. Keep implementation, independent verification and release status distinct.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
