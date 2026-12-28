---
name: software-evolution
description: Evolve a live feature, contract or data representation through coexistence, migration, deprecation or retirement.
---

# Plan migration or retirement

**Inputs** — Impact assessment, supported versions and consumers, data ownership and retention rules, service commitments, recovery options and adoption evidence.

## Method

1. List what remains supported at each phase. Include old clients, stored records, background work and external consumers. Mark the first change that would be difficult or impossible to reverse.
2. Design a compatible sequence. Introduce the new capability, allow coexistence, migrate a bounded group, reconcile results, switch consumers and retire the old path only after exit conditions are met.
3. For each phase define read and write authority, version combinations, retry behavior, consistency checks, abort signal and recovery route. Include incomplete migrations and writes made after cutover.
4. Define how to detect remaining use and verify data completeness or agreed archival. Confirm retention, access and recovery obligations before decommissioning. Do not infer consent to delete from inactivity.
5. Feed each authorized increment to the earliest affected step. Update contracts, examples, compatibility notes and operational records when actual support changes.

**Decision boundary** — AI proposes migration and verification. Obtain explicit authority for breaking commitments, irreversible cleanup and production actions. Treat notices to external parties as separate actions.

**Output** — Evolution plan with phase, populations, support matrix, authority, evidence, exit and recovery conditions, responsible party and final disposition.

**Exit check** — Every phase can be checked and stopped safely or has an explicitly accepted irreversible boundary. Report remaining consumers and residual obligations.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
