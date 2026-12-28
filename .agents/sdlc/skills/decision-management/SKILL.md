---
name: decision-management
description: Resolve or reopen a consequential business or technical choice when multiple behaviors remain compatible with a requirement.
---

# Resolve competing interpretations

**Inputs** — Open question, competing scenarios, applicable authority, scope, decision history and related assumptions.

## Method

1. Construct two outcomes for identical inputs that are both allowed by current wording. Locate the first point of divergence. Check whether an accepted decision or constraint already selects one.
2. Test the premise shared by the options. Consider omitting the feature or deferring it where that would remove an unnecessary dependency.
3. Apply the [decision policy](../../PRINCIPLES.md). For an owner choice, explain each observable consequence and recommend an option with its reason. Preserve room for another response.
4. Record exactly what was decided, by whom and why. Separate delegated technical choices from owner answers. Mark superseded decisions, link their successors and revisit dependent assumptions, examples, tests and releases.

**Decision boundary** — Decide only within delegated scope. Silence, a request for clarification and agreement with an example do not imply approval of unrelated rules.

**Output** — Decision D with question, relevant example, alternatives, outcome, authority, rationale, scope, status, source, successor links and affected records.

**Exit check** — A new reader can tell what governs today and why. If unresolved, identify the specific dependent work that must wait and the next decision maker.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
