---
name: domain-modeling
description: Resolve ambiguous terms, ownership, lifecycle transitions and invariants when product rules interact across contexts.
---

# Model identity, state and rules

**Inputs** — Accepted examples, actual terminology, event timeline where applicable, existing models, contracts and decisions.

## Method

1. Collect nouns and verbs from the scenarios. Give each term a contextual definition and a counterexample. Split identical words that carry different responsibilities across contexts.
2. Test identity by changing a name, repeating an action and replacing an entity. Determine what remains the same, who controls it, which facts are authoritative and which are projections or copies.
3. Build a transition table with current state, command, actor, guard, next state, side effects and rejection behavior. Identify impossible states, terminal states and any restoration path.
4. Express invariants with scope and time. Separate rules that must hold atomically from eventual convergence. Model consistency boundaries around those rules and name who reconciles a delayed or failed dependency.
5. Replay examples against the model. Record conflicts between the intended and implemented behavior and link each consequential ambiguity to a decision.

**Decision boundary** — AI proposes terms and boundaries. The owner settles conflicting meanings that affect behavior. A model does not prescribe a database layout.

**Output** — Glossary and model M with identity rules, contexts, ownership, transitions, invariant IDs, sources and unresolved cases.

**Exit check** — A reader can predict the result of a normal action and a rejected or repeated one without relying on code. Unknown behavior stays explicitly open.

Use the [artifact catalog](../../ARTIFACTS.md) for persistent records. Return to the [procedure](../../PROCEDURE.md) at the agreed scope boundary or next applicable step.
