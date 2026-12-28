---
name: traceability
description: Build or repair links among intent, decisions, requirements, implementation, tests and results. Use when evaluating coverage or invalidation.
---

# Trace obligations to evidence

**Inputs** — Changed IDs, scope, accepted decisions, specification, source locations, test inventory and versioned results.

## Method

1. Start at a material goal or decision. Follow its implementation path through rule, example, changed boundary, test and observed result. Use stable IDs and exact source references. Allow multiple dependencies per record.
2. Trace in reverse from each consequential code change and test assertion to its authority. Record unsupported additions, orphaned tests, rules lacking checks and evidence for a different version.
3. Distinguish a link from actual coverage. Inspect whether a check would fail for a plausible violation. Record applicable environments and uncovered branches, especially permissions and negative effects.
4. On replacement or revision, follow outgoing dependencies and mark affected evidence stale. Reuse earlier evidence only when equivalence of the checked behavior and conditions is supported.
5. Summarize material gaps by risk and route them to the earliest affected step. Keep links alongside existing records unless a separate matrix adds value.

**Decision boundary** — AI can repair references and identify gaps. Only the relevant authority can retire an obligation or accept an exception.

**Output** — Coverage map with source ID, downstream IDs or paths, link meaning, checked revision, evidence status, gap and next owner.

**Exit check** — A claim can be followed from the original goal to its actual evidence and back. A missing, stale or non-discriminating check cannot count as a pass.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
