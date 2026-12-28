---
name: security-review
description: Assess defensive controls for a change involving sensitive data, trust boundaries, permissions, dependencies or exposure. Use for design and implementation review.
---

# Review product safeguards

**Inputs** — Authorized review scope, affected data and roles, trust boundaries, security requirements, relevant configuration and expected failure behavior.

## Method

1. Map where protected data enters, crosses boundaries, persists, appears in logs or leaves the product. Identify the authorized actor and purpose at each boundary.
2. Review the design and change set for server-side authorization, account or tenant separation, input handling, secure defaults, secret management, dependency provenance and data minimization as applicable.
3. Compare required controls with existing evidence. Use authorized local tests with synthetic identities and fixtures to confirm expected allow and deny decisions, including absence of unintended state changes.
4. Check failure handling, redaction, auditability, revocation and recovery. Record missing evidence separately from confirmed control failures. Avoid recording real credentials or private content.
5. Prioritize findings by affected users, exposure and consequence. Recommend the smallest protective correction, owner and regression check. Recheck the relevant controls after the fix.

**Decision boundary** — Stay within authorized defensive review. Do not act on live accounts or change production permissions. The accountable owner resolves material residual risk within policy.

**Output** — Findings linked to revision, data flow, requirement, control, expected behavior, evidence, risk, remediation and disposition.

**Exit check** — Account for every changed trust boundary and mark unverified controls. An unresolved required safeguard prevents release of the affected change.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
