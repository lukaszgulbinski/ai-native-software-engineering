---
name: test-design
description: Design or implement tests from agreed examples, properties and failure risks. Use for coverage gaps, regressions or unreliable checks.
---

# Translate obligations into executable checks

**Inputs** — Acceptance examples, invariants, changed boundaries, existing test suite, environment and evidence obligations.

## Method

1. Map each claim to the cheapest layer that can observe it. Use unit checks for pure rules, integration checks for persistence or contracts, and a small set of full paths for interactions that span boundaries.
2. Construct minimal fixtures with stable identity, isolated data, explicit clocks and deterministic inputs. Use representative real boundaries where a mock would assume the behavior being checked.
3. Pair ordinary cases with discriminating failure cases. Assert final state, forbidden effects and relevant downstream calls. For concurrency or retries, control interleavings and distinguish duplicate actions from duplicate delivery.
4. Where practical, show the check fails on the previous behavior or a controlled faulty example. Investigate checks that always pass, depend on run order or silently skip unavailable dependencies.
5. Record repeatable commands, relevant seeds, fixture versions and environment requirements. Keep criteria independent of private implementation details.

**Decision boundary** — AI selects test techniques within scope. Reopen ambiguous expected results. Do not silently drop a required check because a tool or environment is missing.

**Output** — Test T linked to AC, INV or QR with layer, setup, oracle, invocation, cleanup and evidence limits. Record unimplemented obligations separately.

**Exit check** — Checks distinguish meaningful regressions, are repeatable in the stated environment and retain the accepted expected outcomes.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
