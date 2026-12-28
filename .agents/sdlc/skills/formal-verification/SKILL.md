---
name: formal-verification
description: Apply precise modeling, property checking or proof to a scoped software invariant or transition when ordinary examples leave a consequential gap.
---

# Analyze a critical property

**Inputs** — Rule or invariant, domain transitions, relevant implementation or contract, allowed tools, assumptions and required assurance level.

## Method

1. State a property with explicit quantifiers and scope. For example, after a rejected reservation, the available capacity must be unchanged. Distinguish safety from eventual progress and list any fairness assumptions.
2. Choose the smallest suitable technique. Use a transition table for finite hand analysis, generated properties for sampled executions, bounded exploration for interleavings or a proof tool for a required general guarantee. Give the rationale.
3. Define initial states, transitions, guards, environmental assumptions and bounds. Check consistency and reachability. Exhibit a valid trace reaching the premise and a deliberately faulty transition that the check can detect.
4. Run the authorized analysis. Save tool version, inputs, parameters, command, status and witness or counterexample. Distinguish an exhausted bound, timeout and proof. If unavailable, report the exact unverified claim.
5. Replay a counterexample against the agreed rule. Classify it as a product ambiguity, model error or implementation defect. Map abstract steps to concrete operations and derive a conformance or regression check.

**Decision boundary** — AI chooses a method proportionate to risk. Changes to required properties, assumptions affecting business behavior or assurance levels require the corresponding decision authority.

**Output** — Formal record FM with property ID, semantics, method, limits, reproducible result, non-vacuity evidence, witness and implementation mapping.

**Exit check** — State exactly what was established and for which model or revision. Never generalize sampled or bounded results beyond their scope. A model result alone does not establish code conformance.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
