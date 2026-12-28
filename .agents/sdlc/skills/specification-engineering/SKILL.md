---
name: specification-engineering
description: Create or revise the behavioral specification for a bounded change, including business rules, invariants, contracts and exceptions.
---

# Specify observable behavior

**Inputs** — Scoped outcome, accepted decisions, model, assumptions, examples, compatibility obligations and known implementation behavior.

## Method

1. Define one obligation per stable ID. Write who may perform which action, from which state, under what conditions, and what an observer can see afterward. Specify prohibited effects and unchanged state on rejection.
2. Define invariants separately from one-off examples. State the affected population, timing and consistency boundary. For time-dependent rules name the clock, inclusivity and effect of late execution where material.
3. For changed boundaries, describe inputs, outputs, validation, error semantics, duplicate handling, ordering and compatibility. Preserve freedom of implementation unless the interface or constraint is binding.
4. Search for two permitted outcomes that differ observably for the same context. Distinguish intentional variability from underspecification. Work through exceptions, contradictions and superseded decisions before adding detail.
5. Connect each material rule to a decision and a verification obligation. Leave open or deferred behavior visibly outside the approved baseline and preserve the last accepted version.

**Decision boundary** — AI supplies wording and consistency checks. Escalate a new product commitment or a disputed observable result. A current code path alone is insufficient authority.

**Output** — Specification containing scope S, rule R and invariant INV records, contract C changes, illustrations, exceptions, acceptance links, status and remaining questions.

**Exit check** — An independent reader can derive expected outcomes for the scoped cases. Any unresolved material discrepancy blocks only the affected obligations.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
