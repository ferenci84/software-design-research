# Design Principles and Decision Lenses

Establish the source-supported layer above patterns so developers can reason
about what makes a design appropriate rather than start from a pattern name.

## Requirements checklist

### Functional requirements

- [ ] Foundational design principles are explained in relation to developer
      problems and relevant software qualities.
- [ ] Readers can use a coherent set of decision lenses to examine a design
      without treating them as a universal score or pattern checklist.
- [ ] The material connects principles to concrete design questions and
      conditions rather than presenting slogans.

### Non-functional requirements

- [ ] Established sources, differing interpretations, and project synthesis
      remain distinguishable.
- [ ] The explanations apply across paradigms where supported and identify
      where a claim depends on a language, runtime, or semantic model.

Parent Task: tasks/20261201-shared-software-design-knowledge/000-main.md

Depends On:
tasks/20261201-shared-software-design-knowledge/010-strategy-pilot.md

## Questions affecting scope

Use the reviewed pilot to propose a bounded first set of principles. The agenda
is a source of questions, not a requirement to exhaustively summarize every
software-design book.

If a principle cannot be explained honestly without a much broader theoretical
or empirical study, record that limit and propose the boundary before expanding.

## References

### Start here

1. Parent task, Requirements checklist, Approved product direction, Dependency
   and acceptance map, and Scope boundaries.
2. Dependency task's completion and pilot checkpoint; then
   `docs/research/strategy-pilot.md` and `docs/guides/strategy-choices.md`.
   Stop if the dependency or human checkpoint is incomplete.
3. `docs/development/evidence-and-review.md`, in full.
4. `docs/development/conceptual-framework.md`, Distinct concepts, Candidate
   principle areas, Human review lenses, and Working comparison vocabulary.
5. `docs/development/research-agenda.md`, Principles and decision lenses.
6. `sources/source-register.md`, S01, S03–S05, S07–S13, S19–S23.
   Select exact passages based on the bounded questions; do not read all books
   indiscriminately.

## Known facts and supporting details

The project is organizing principles above patterns. This does not imply that
all sources agree on one list of principles or their relative priority.

Research should distinguish a quality such as modifiability from a principle
such as information hiding and a concrete pattern such as Strategy.

Human comprehensibility is not captured by line count or the number of named
abstractions. A shorter implementation may hide dependencies; a longer
implementation may make policy explicit. These are hypotheses and review
questions to relate to evidence, not universal comparisons.

The initial source register is a navigation map. Exact original passages remain
the basis for claims. A publisher summary is not adequate evidence for a
specific book argument.

## Research directions

### Modularity and information

Investigate decisions likely to change, representation boundaries, cohesion,
coupling, interface obligations, and the knowledge required to reason locally.

Questions:

- What is hidden, and what should remain visible?
- Which client assumptions become dependencies?
- What can be changed without affecting clients?
- When does generalization widen an interface and increase what readers must
  learn?
- How should examples separate information hiding from merely moving code?

### State, effects, and composition

Investigate ownership, mutable and immutable state, deterministic decisions,
external interaction, identity, lifetime, and behavior composition.

Do not treat “functional” as an automatic guarantee of clarity or “object”
as an automatic requirement for mutable state.

Questions:

- Which state is essential to the problem?
- Which coordination can be separated from deterministic computation?
- What effects are visible through the contract?
- Does a boundary preserve invariants and make failures attributable?

### Complexity and flexibility

Compare advice about reducing entanglement, deep modules, small units,
additive change, and composition with their original contexts intact.

Questions:

- Is the design flexible in the direction that matters?
- What does the ordinary case pay for an extension point?
- Does abstraction reduce repeated policy or require a new mental model?
- Which decisions can remain reversible?
- When are duplicated-looking fragments not the same responsibility?

### Behavioral contracts

Investigate substitution as behavior a client can rely on, across interfaces,
functions, modules, and plugins. Separate syntactic compatibility from valid
replacement and identify the role of effects and invariants.

### Quality trade-offs

Use quality-oriented methods to connect a principle to an actual concern.
Avoid claims that a pattern is universally maintainable, testable, or efficient.
State the condition or scenario under which the claim matters.

## Expected outputs

- `docs/research/principles-and-decision-lenses.md`: source-supported synthesis,
  terminology differences, unresolved tensions, and scope.
- `docs/guides/reasoning-about-design.md`: a reader-oriented introduction to
  applicable principles and questions.
- Original source notes where needed, plus source-register corrections.
- Focused conceptual-framework updates preserving one authoritative shared
  vocabulary.
- A concise handoff identifying which ideas the paradigm, comprehension,
  pattern, decision-process, and human–AI tasks can rely on.

Do not duplicate the complete cognitive research or decision workflow owned by
other tasks. This task owns foundational reasoning and its vocabulary.

## Evidence and acceptance

Use precise original passages for foundational definitions and clearly labeled
synthesis for connections between authors.

Concrete examples should demonstrate why a principle affects a decision.
Where behavior is asserted, provide executable evidence proportionate to it.
Where interpretation is the result, do not claim a unit test proves it.

Human review concerns whether the explanations help a developer reason,
avoid slogans, represent disagreement fairly, and keep the abstraction level
useful.

## Boundaries

- No universal numerical design score.
- No complete software-quality taxonomy.
- No new pattern names.
- No mandatory chapter-length treatment of every source.
- No broad empirical claims about reader performance without evidence.
- No replacement of pattern comparisons or paradigm semantics with this page.

## Planning state

No execution plan is retained. After the pilot checkpoint, use the reviewed
outputs to propose the bounded approach, expected source passages, and reader
deliverable for approval before execution.