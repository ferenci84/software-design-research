# Paradigms and Forms of Abstraction

Explain which design ideas can cross paradigms and where representation,
semantics, or extension direction makes the choice materially different.

## Requirements checklist

### Functional requirements

- [ ] Readers can distinguish design intent from its object, function, closure,
      module, data-type, or other relevant representation.
- [ ] Bounded comparisons identify shared behavior and meaningful semantic
      differences rather than asserting blanket equivalence.
- [ ] The material helps developers choose representation according to state,
      effects, contracts, composition, and expected change.

### Non-functional requirements

- [ ] Established sources support abstraction claims and language assumptions
      are explicit.
- [ ] No paradigm is treated as the universal default or a synonym for code
      quality.

Parent Task: tasks/20261201-shared-software-design-knowledge/000-main.md

Depends On:
tasks/20261201-shared-software-design-knowledge/010-strategy-pilot.md

## Open questions

Select the smallest set of paradigms and language features needed for the
first useful comparison. OO and functional forms are central initial subjects;
actors and data-oriented design are important adjacent questions, not a
requirement for exhaustive treatment in the first deliverable.

Agree on example languages and semantic boundaries in the plan. Avoid changing
the required outcome merely to make one representation easy to demonstrate.

## References

### Start here

1. Parent task, Approved product direction, Research and writing state, and
   Scope boundaries.
2. Dependency completion and checkpoint, then
   `docs/research/strategy-pilot.md` and `docs/guides/strategy-choices.md`.
3. `docs/development/evidence-and-review.md`, especially Synthesis and
   disagreement and Examples and executable evidence.
4. `docs/development/conceptual-framework.md`, Paradigm questions and
   Connection to established patterns.
5. `docs/development/research-agenda.md`, Paradigms and semantic representation.
6. `sources/source-register.md`, S02–S05, S10, S12, S13, S15.

Use sibling findings only if they exist and are accepted; do not assume the
principles task has completed when this independently eligible task begins.

## Known facts and supporting details

The project seeks reusable understanding across languages, not a translation
table that implies all forms are interchangeable.

Closures and object instances can both be candidates for encapsulating local
state. The relevant comparison depends on observable behavior, ownership,
identity, aliasing, lifetime, effect, concurrency, and extension mechanisms.

A stateless object need not be effect-free. A function without explicit state
parameters need not be pure. The research must explain these distinctions
without making purity a prerequisite for every useful design.

The direction of likely change matters. Compare adding operations over fixed
variants with adding representations under a stable operation set. Establish
what the expression problem means in its source before applying the label.

## Research questions

### Behavior and representation

- What contract is shared between compared forms?
- What differences remain observable?
- Which language features expose or conceal those differences?
- What should a reader inspect to verify a claimed substitute?

### State and effects

- Where is state stored, who can reach it, and how long does it live?
- Which state is owned versus shared or aliased?
- How are initialization, cleanup, failure, and cancellation represented?
- Which observations require concurrency or resource semantics beyond a small
  example?

### Composition and extension

- How do higher-order functions, objects, modules, ADTs, and interpretation
  support modularity?
- Which changes require edits to existing stable parts?
- Does the language provide exhaustiveness or interface checks?
- How do generic functions, interfaces, type classes, pattern matching, or
  effects alter the comparison?

### Reviewability

- Can the role be recognized in the paradigm's ordinary idioms?
- Is a named pattern unnecessary ceremony in one representation?
- Does a translation make execution or dependency selection less visible?
- What does a reviewer need to learn before assessing the option?

## Candidate comparison set

The plan should select a bounded useful subset:

| Intent | Candidate forms |
|---|---|
| Interchangeable operation | Strategy object, first-class function |
| Configured local behavior | Closure, object with captured dependencies |
| Stateful abstraction | Object instance, closure environment, module instance |
| Operations over alternatives | ADT plus functions, subtype methods |
| State transitions | State objects, reducer, transition table |
| Behavior around behavior | Decorator, higher-order composition |
| Traversal and interpretation | Visitor, fold, pattern matching |

This list preserves research direction and is not an exhaustive acceptance
matrix.

## Expected outputs

- `docs/research/paradigms-and-abstraction.md`: original-source analysis,
  distinctions, comparison boundaries, and unresolved questions.
- `docs/guides/representing-design-ideas.md`: a reader-facing guide to bounded
  cross-paradigm reasoning.
- Small original examples under `examples/abstraction/` if needed.
- Source notes and register updates.
- Corrections to the conceptual framework when evidence invalidates an
  informal equivalence.
- A handoff for pattern comparison and decision-process work that names
  established distinctions and example limits.

## Evidence and acceptance

Semantic claims need source support or explicit demonstrated behavior.
Runnable examples should use equivalent requirements and check the claimed
common behavior. Exclusions should be explicit rather than implied by tests.

Human review concerns whether comparisons are fair, useful, idiomatic, and
clear about differences. Do not equate reader preference with proof of one
paradigm's superiority.

## Boundaries

- No universal object/function equivalence theorem.
- No rewriting all patterns into every language.
- No requirement to build an effect system or language interpreter.
- No treating fields, classes, purity, or immutability as automatic quality
  metrics.
- No claiming operational equivalence where only output examples were checked.

## Planning state

After the pilot checkpoint, propose a bounded comparison and evidence approach
for approval. No execution plan is retained in this handoff.