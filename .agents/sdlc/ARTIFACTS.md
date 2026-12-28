# Product artifacts

Use this catalog with the [procedure](PROCEDURE.md). Store product knowledge in the project's existing locations outside the SDLC package. The names below are examples. A single issue, document, model or test suite can cover several records. A short answer can stay in the conversation. Durable changes need enough information for another session to verify and maintain them.

## Shared conventions

For a consequential record keep a stable ID, scope, source, status, content and relevant dependencies. Add the responsible decision maker and revision where needed. A source may be an owner answer, an agreed contract, an observation or a linked decision. Preserve the difference. Use existing identifiers when present. Prefixes below are local defaults.

- **Proposed** means awaiting a choice. **Assumed** means provisionally used under the risk policy. Only a source with authority can make a choice **confirmed**. Record any conflicting observation as **contradicted** until resolved. Mark a replaced record **superseded** and link its successor. Preserve prior content in history.
- Keep acceptance, verification and delivery status separate. A confirmed rule can fail verification. A verified change may be unreleased. Record a check as passed, failed, blocked or unrun. For an inapplicable obligation, explain why it does not apply.
- Prefer links to canonical content. On a rule, environment or revision change, mark dependent evidence stale until its applicability is re-established. Never recycle an ID or overwrite a past result to describe a new run.

## Catalog

| Record and example location | Minimum useful content | Create or revisit when |
| --- | --- | --- |
| Intent I · intent.md | Original goal or source, actor, problem, motivation, desired effect, constraints, suggested solution, unknowns | A goal arrives or changes. Preserve corrections. |
| Product and scope S · scope.md | Current user journey, value and success signal, included outcome, exclusions, dependencies, risks, stop point | Selecting or revising an increment. |
| Domain M · glossary or domain model | Terms by context, identity, actors, events, commands, transitions, ownership, invariants, open cases | A concept, process, boundary or exception affects behavior. |
| Decision D · decisions.md | Question, options, consequences, source, choice, reason, status, replaced IDs | Resolving or reopening a material choice. |
| Assumption A or question Q · issue or decision log | Claim or gap, affected scope, exposure, fallback, resolver and revisit condition | Missing knowledge could affect work. Close with a decision or evidence link. |
| Requirement R or invariant INV · specification.md | Actor, guard, action, observable effect, unchanged state, failures, related decisions and examples | Behavior changes. Keep implementation details only when contractual. |
| Quality QR · specification.md | Scenario, workload, target or qualitative rubric, environment, measurement and risk owner | A quality constraint can change acceptance or design. |
| Interface UX, contract C or architecture ADR · design notes | States and interactions or boundary and schema, compatibility, alternatives, constraints, choice, migration and impact | An interaction or technical decision has lasting consequences. Mark exploratory prototypes as disposable. |
| Acceptance AC · examples or executable scenarios | Source rule, precondition, action, expected results and forbidden effects, evaluator and method | Before implementation or when intent changes. Preserve approval history. |
| Formal model FM · model files and analysis notes | Property, model semantics, assumptions, bounds, tool configuration, counterexamples and implementation mapping | Stronger reasoning is warranted. Repeat after relevant model or code changes. |
| Work W · issue or plan | Increment, dependencies, affected components, sequencing, ownership, checks and stopping point | Planning a nontrivial change or coordinating independent work. |
| Implementation and tests T · source control | Change set, migration, test or check locations, linked obligations and run instructions | Code, data shape, configuration or checks change. |
| Evidence E · CI result or review | Exact revision or captured diff, rule and check IDs, command or method, environment, evaluator, expected vs actual, status, limits and findings | Each verification run. Retain the original evidence for previous versions. |
| Release REL and operations OP · release record or runbook | Version, environment, permission scope, rollout, signals, stop and recovery plan, observation window, outcome and follow-up | Readiness, deployment, incident, migration or retirement. |
| Handoff H · current issue or short note | Goal, scope, last completed step, change state, pending decisions, relevant links, next action and recheck trigger | Pausing or transferring work. Reconcile against current files on resume. |

## Worked trace

A team wants customers to retry saving an item without creating duplicate entries.

| ID | Content | Depends on |
| --- | --- | --- |
| I-1 | Keep a single saved item when a request is retried. | Owner's request |
| D-1 | Uniqueness is per account and stable item ID. A display-name change preserves identity. | I-1 and owner clarification |
| R-1 | A second save of the same item leaves one entry, including after a rename. | D-1 |
| AC-1 | Given a saved item renamed since the first save, retry saving it. Expect one entry with the current name. | R-1 |
| AC-2 | A different account saves the same item. Both accounts retain one entry each. | D-1 |
| T-1 | Run the retry and account-isolation scenarios against the persistence boundary. | AC-1, AC-2 |

This example stops before execution. Evidence would require the actual revision, run conditions and results. A change to identity semantics reopens both examples and their checks.
