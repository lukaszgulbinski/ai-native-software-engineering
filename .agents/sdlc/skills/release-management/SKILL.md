---
name: release-management
description: Evaluate readiness for a named environment or carry out an explicitly authorized release with a recovery path.
---

# Assess and deliver a release

**Inputs** — Exact candidate, acceptance and review evidence, target environment, current deployed version, operational constraints and authorization.

## Method

1. Match the artifact to the verified revision and build inputs. Check required gates, configuration, dependency versions, data compatibility and any pending migrations. Flag evidence for different revisions.
2. Define rollout units, user-visible health check, operational baseline, observation window and stop conditions. Identify who can halt rollout. Confirm a rollback or forward recovery path that preserves data.
3. For a readiness request, report technical readiness, acceptance and permission separately and stop. For deployment, confirm explicit target, candidate, scope, timing and permitted recovery actions.
4. Use the project's release process. Limit initial exposure where possible. Verify actual deployed identity, primary user outcome and operational health before expanding. Halt on a stop condition and take only authorized recovery actions.
5. Record actual changes, remaining exposure, observed results and follow-up. If monitoring is incomplete, report the remaining observation requirement.

**Decision boundary** — Use existing permission only for its intended scope. A passed readiness review never authorizes deployment. Escalate an unapproved migration, irreversible step or change of target.

**Output** — Release REL with candidate, target, prerequisite evidence, authority, rollout and recovery plan, decision, actual deployment state, observations and owner.

**Exit check** — State whether the change is blocked, technically ready, deployed, rolled back or awaiting observation. No claim exceeds the verified target and time window.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
