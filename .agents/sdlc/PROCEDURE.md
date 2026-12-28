# AI-Native SDLC · v0.3

Turn a person's goal into a verified, maintainable product increment. The [version](VERSION), [principles](PRINCIPLES.md), [artifact catalog](ARTIFACTS.md) and linked skills travel together. To install, copy the complete `.agents/sdlc/` directory and merge a link to this procedure into the target project's AGENTS.md. Preserve its other instructions.

## How to run

1. Read the principles, check project constraints and identify the requested deliverable. For a question, consult the relevant sources and answer. For review only, report findings without modifying the product. Do not expand a task into a full release.
2. Locate current product records, accepted decisions, relevant code and tests. Consult the catalog for the records you need. Start a new goal at step 1. Resume at the earliest affected step when prior outputs remain valid. For a change to an existing product, first assess its impact using step 7.
3. For each applicable trigger below, **open the linked SKILL.md and follow it**. Resolve paths relative to this file, regardless of automatic skill discovery. Read only the skills needed now. If a selected file is missing, report its path, preserve completed work and continue independent tasks. A direct invocation uses the same principles and returns here for the next decision.
4. Use existing evidence if it satisfies the step. Apply the exit check at each transition. When blocked, return to the step that can resolve the gap. If the agreed scope ends here, report the result and remaining uncertainty. Progress within the authorized scope without asking for routine confirmations.

## Skills used across steps

| Trigger | Open and apply | Result |
| --- | --- | --- |
| Starting with existing work, resuming, pausing or handing off | [context-management](skills/context-management/SKILL.md) | Reconciled starting point or resumable handoff |
| Work splits into roles, parallel tasks or an independent review | [agent-orchestration](skills/agent-orchestration/SKILL.md) | Bounded assignments, permissions, integration and review |
| Creating or revising durable product knowledge | [knowledge-management](skills/knowledge-management/SKILL.md) | Canonical records with lifecycle and provenance |
| A decision, requirement or check gains or loses dependencies | [traceability](skills/traceability/SKILL.md) | Impact and coverage links from goal to evidence |
| Missing knowledge, an owner decision, feedback or permission is needed | [human-interaction](skills/human-interaction/SKILL.md) | Focused question, answer or explicit pending decision |
| Moving between steps or declaring a deliverable ready | [quality-gates](skills/quality-gates/SKILL.md) | Supported transition, rework route or blocker |

## 1. Interpret intent

Open [intent-capture](skills/intent-capture/SKILL.md) for a new goal or a material correction. The owner supplies the purpose. AI separates the desired effect from proposed means and preserves their words.

**Exit** — An intent record identifies the goal, known users, outcome and unknowns. Ask about material ambiguity. Stop here for an intent-only request.

## 2. Bound the change

- Open [product-discovery](skills/product-discovery/SKILL.md) when user value, existing alternatives or a success signal remain unclear.
- Open [scope-definition](skills/scope-definition/SKILL.md) when choosing or changing a deliverable. Ask the owner only about consequential priorities or commitments.

**Exit** — One demonstrable outcome has a starting state, success example, exclusions, risks and stopping point. Return to step 1 for conflicting goals.

## 3. Explore the domain

- Open [agentic-event-storming](skills/agentic-event-storming/SKILL.md) for processes with time, handoffs or several actors. AI drafts the timeline and isolates important questions.
- Open [domain-modeling](skills/domain-modeling/SKILL.md) for ambiguous terms, ownership, identities, boundaries or state rules.
- Open [exploratory-prototyping](skills/exploratory-prototyping/SKILL.md) when a disposable demonstration would distinguish alternatives more cheaply than further discussion.

**Exit** — Relevant scenarios, terms, exceptions and competing outcomes are visible. Bring missing domain knowledge to the owner when needed. A simple change can reuse an existing example.

## 4. Resolve decisions

- Open [decision-management](skills/decision-management/SKILL.md) when a material choice or conflict requires a resolution. The owner decides consequential business questions.
- Open [assumption-management](skills/assumption-management/SKILL.md) for gaps that could be addressed provisionally or need evidence.

**Exit** — Each material dependency has a supported decision, a permitted reversible assumption or an explicit blocker. Only unaffected scope can proceed past a blocker. Revisit steps 2–3 if options change the scope or model.

## 5. Specify and plan verification

- Open [specification-engineering](skills/specification-engineering/SKILL.md) to define or revise observable behavior, contracts, rules and invariants.
- Open [quality-requirements](skills/quality-requirements/SKILL.md) for material quality constraints or missing acceptance thresholds.
- Open [ux-design](skills/ux-design/SKILL.md) for user-facing flows, interaction states and accessibility.
- Open [architecture-design](skills/architecture-design/SKILL.md) for component boundaries, data ownership, technology choices, contracts or migrations.
- Open [formal-verification](skills/formal-verification/SKILL.md) when a critical property, interacting states or an explicit obligation warrants stronger analysis. Revisit on implementation changes.
- Open [acceptance-design](skills/acceptance-design/SKILL.md) to define or challenge independent expected outcomes before building.

**Exit** — The scoped rules and relevant qualities have checks, expected outcomes and responsible evaluators. Confirm new business commitments with the owner. Return counterexamples to steps 3–4. A specification-only request ends with the agreement status and open questions.

## 6. Build and verify

- Open [implementation-planning](skills/implementation-planning/SKILL.md) when dependencies, sequencing or rollback require coordination.
- Open [test-design](skills/test-design/SKILL.md) to translate accepted examples and risks into executable checks.
- Open [implementation](skills/implementation/SKILL.md) for authorized code, schema or configuration changes.
- Open [security-review](skills/security-review/SKILL.md) for changes to trust boundaries, authorization, sensitive data, dependencies or exposure. Apply during design as well when needed.
- Open [independent-verification](skills/independent-verification/SKILL.md) to evaluate a candidate change or review an existing implementation against independently derived expectations.

**Exit** — Changes are linked to reproducible checks and any required review. Correct implementation failures here. Return flawed criteria to step 5 and changed intent to step 1. Identify unrun checks and pending human validation. Report a verified increment separately from a release.

## 7. Deliver, observe and evolve

- Open [release-management](skills/release-management/SKILL.md) to assess readiness or deliver an authorized release. Verify target-specific permission before production action.
- Open [operations](skills/operations/SKILL.md) for post-release observation, incidents, maintenance or unexpected cost.
- Open [change-impact-analysis](skills/change-impact-analysis/SKILL.md) when a request or finding could invalidate current behavior, decisions, contracts or evidence.
- Open [software-evolution](skills/software-evolution/SKILL.md) for compatibility changes, staged migration, deprecation or retirement.

**Exit** — Record the actual delivery state, recovery path, observations or pending monitoring and next action. Route changed goals to step 1, revised boundaries to step 2, new domain facts to step 3 and implementation defects with unchanged obligations to step 6.

## Example routes

- **Clarify a new idea** — Step 1, then stop after returning the interpretation and any material question. No implementation is implied.
- **Repair a regression** — Assess impact at step 7. Reuse an existing rule and acceptance example if still valid. At step 6 reproduce, repair and verify. Return the evidence without deploying unless requested.
- **Introduce a new workflow** — Start at step 1. Use a timeline for handoffs, resolve choices, specify and verify one increment. A counterexample can reopen an earlier decision before release.
- **Readiness review** — Use step 7 against the exact release candidate. Report missing evidence and permission separately. Do not deploy.
