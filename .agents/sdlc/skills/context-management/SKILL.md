---
name: context-management
description: Restore context for an existing product, a new session or an interrupted change. Leave a compact handoff when pausing or transferring work.
---

# Resume or hand off work

**Inputs** — Current request, project instructions, scope, authoritative records, latest handoff, code and test state, available permissions.

## Method

1. Identify the current goal and requested stop point. Read the nearest applicable instructions and the last relevant handoff. Inspect the working state before assuming files, revisions or environment match that handoff.
2. Follow links to accepted scope, decisions and evidence. Resolve superseded records. Compare actual code and test state with intended behavior and distinguish unfinished work from unrelated local edits.
3. Classify statements as still current, changed or unverified. If a link is missing, search the existing project by stable ID or behavior. Surface only consequential gaps that cannot be resolved from available sources.
4. Resume at the earliest affected step. Recheck evidence invalidated by changes. Do not restart completed discovery or ask the owner to restate decisions already available.
5. When pausing, leave the goal, current version or diff, last verified action, pending decisions, permissions, next concrete action and relevant file or check references. Omit private data and unnecessary transcript detail.

**Decision boundary** — AI reconstructs the state from evidence. A historical instruction or handoff does not expand current authorization. Ask about unresolved conflicts only where they affect the next action.

**Output** — Reconciled working context or handoff H with scope, state, evidence, blockers and next check. Use the existing project location.

**Exit check** — A fresh session can identify what to do next, why, which version to use and what remains unverified without relying on chat memory.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
