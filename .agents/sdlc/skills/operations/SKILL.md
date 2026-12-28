---
name: operations
description: Assess post-release outcomes, investigate an incident or plan maintenance when health, user impact or cost changes.
---

# Observe the running product

**Inputs** — Environment, release record, allowed telemetry, expected user outcome, baseline, service objectives and incident procedures.

## Method

1. Establish the relevant time window, affected population, release and data coverage. Check telemetry freshness and missing observations before interpreting silence as success.
2. Compare a user-visible signal with relevant error, latency, resource, reliability or cost indicators. Use equivalent traffic windows or cohorts when possible. Record uncertainty about attribution.
3. For an incident, identify scope and urgency. Follow the existing incident plan, contain only within authorization and preserve a redacted timeline. Separate observed facts, proposed causes and actions already taken.
4. Check recovery against the original failure signal and a representative user outcome. Distinguish temporary mitigation from a verified fix. Identify recurrence risks and checks that would detect them sooner.
5. Route changed needs, reliability work or unexpected operating cost into the next cycle. Give each follow-up a trigger, responsible party and observable desired outcome.

**Decision boundary** — AI analyzes permitted data and recommends actions. Production intervention, customer communications or data access beyond scope require explicit authority.

**Output** — Operations OP with release, timestamps, baseline, observed deltas, impact, confidence limits, actions, recovery evidence and follow-up.

**Exit check** — The record supports a bounded conclusion for a stated window, or identifies the missing signal and next check. Do not promise unattended monitoring without a running mechanism.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
