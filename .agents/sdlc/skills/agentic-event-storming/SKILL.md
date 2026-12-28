---
name: agentic-event-storming
description: Draft and challenge a chronological model when outcomes depend on actors, handoffs, timing or asynchronous behavior. Use before committing to domain boundaries.
---

# Discover a process through events

**Inputs** — One scoped story, actors, external systems and known business decisions. A written timeline is enough.

## Method

1. Draft a big-picture timeline in past-tense business events. Keep each event as a proposed fact until supported. Use separate lanes for actors and external systems when their views differ.
2. Work backward from the desired final event. For each transition identify initiator, command, required information, decision rule, resulting event and any policy that triggers the next command. Name the authority for each fact.
3. Replay a concrete happy path. Mark uncertainty at the exact transition where alternatives diverge. Change one condition at a time, such as an acknowledgement arriving late, cancellation during processing or a repeated command.
4. Ask a focused business question where competing timelines affect rights or outcomes. Update all affected transitions and distinguish observed events from inferred causes.
5. Group related vocabulary and rules into candidate contexts. Keep the model independent of messaging infrastructure, storage strategy and any event-sourcing decision.

**Decision boundary** — AI drafts, tests and revises the timeline. The owner resolves consequential policy choices. Do not simulate stakeholder agreement.

**Output** — Domain M with ordered actor, command, condition, event, policy, subsequent action, context, exception and linked decision or open question per relevant transition.

**Exit check** — Replay both normal and interrupted paths. Every important change in state has a trigger and an owner or an explicit unresolved gap.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
