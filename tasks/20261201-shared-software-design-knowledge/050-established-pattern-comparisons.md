# Established Patterns Across Paradigms

Produce bounded comparisons that connect documented patterns to principles,
decision context, paradigm-specific forms, and reviewable implementations.

## Requirements checklist

### Functional requirements

- [ ] Selected established patterns are explained through concrete design
      problems and relevant principles rather than names alone.
- [ ] Comparisons help readers recognize appropriate forms, simpler adequate
      alternatives, and important differences across paradigms.
- [ ] The material gives humans and AI a shared basis for proposing viable
      options and checking whether an implementation matches the selected idea.

### Non-functional requirements

- [ ] The original pattern, language-specific idioms, and this repository's
      adaptations remain distinct and source-supported.
- [ ] The work stays bounded and does not require a complete pattern encyclopedia
      before useful guidance is delivered.

Parent Task: tasks/20261201-shared-software-design-knowledge/000-main.md

Depends On:

- tasks/20261201-shared-software-design-knowledge/020-principles-and-decision-lenses.md
- tasks/20261201-shared-software-design-knowledge/030-paradigms-and-abstraction.md
- tasks/20261201-shared-software-design-knowledge/040-human-comprehension-and-review.md

## Open questions and design choices

Select a small coherent first group in the plan after reading accepted
dependencies. State and Visitor-related comparisons are strong candidates, but
the agenda is not a requirement to complete all listed patterns.

Decide whether each comparison is one guide or part of a connected guide.
Do not impose a page type simply because a pattern name exists.

## References

### Start here

1. Parent task, Approved product direction, Dependency and acceptance map,
   Expected outputs, and Scope boundaries.
2. Declared dependencies and their completion evidence.
3. `docs/guides/reasoning-about-design.md`,
   `docs/guides/representing-design-ideas.md`, and
   `docs/guides/reviewing-designs.md` as accepted.
4. `docs/development/evidence-and-review.md`, in full.
5. `docs/development/research-agenda.md`, Established pattern studies.
6. `docs/research/strategy-pilot.md` and `docs/guides/strategy-choices.md`.
7. `sources/source-register.md`, S14–S16 first; then S02–S05, S12, S17–S18,
   and S25 only for the chosen comparisons.

If dependency guides do not exist or are not accepted, report the gap rather
than invent their conclusions.

## Known facts and supporting details

The Strategy pilot is the starting case, not a template that every pattern must
match. The principle, paradigm, and comprehension work provide reviewed
vocabulary and boundaries.

An established pattern can have a different implementation burden in another
language. A first-class function may express an interchangeable operation
without a class hierarchy. That does not settle whether state, several
operations, identity, lifetime, or effects require a different abstraction.

Pattern relationships may be useful for navigation. Do not equate every related
construct or convert a comparison into an unsupported new universal pattern.

## Candidate studies

### State

Compare State objects, tagged state plus transition function/reducer, a
transition table, and actor behavior only where their semantics fit the same
problem.

Investigate visible state space, valid transitions, impossible states, state
ownership, side effects, failure, and how changes are reviewed.

Do not make the State pattern stand for every form of stateful programming.

### Visitor, Interpreter, and Fold

Investigate extending variants versus operations, traversal ownership,
exhaustiveness, and where behavior lives.

Compare concrete uses rather than assert that all three constructs solve the
same problem. Use the expression-problem discussion only after its original
conditions are established.

### Command, Decorator, and Adapter

Potential comparisons:

- Command object versus closure/thunk versus data interpreted later.
- Decorator object versus higher-order composition or middleware.
- Adapter object versus mapping function or a boundary module.

Investigate which abstraction is needed for serialization, undo, state,
resource ownership, composition order, or external vocabulary.

### Observer, Iterator, and absence

Potential comparisons:

- Observer and event streams: subscription ownership, lifetime, backpressure,
  failure, and ordering may change the problem.
- Iterator and generator/lazy sequence: demand, resource lifetime, and effects
  matter.
- Null Object and Option/Maybe: these handle absence differently and need not
  preserve the same client obligations.

These are retained possibilities. Do not broaden an approved study to include
all of them without a material-scope discussion.

## Reader experience

A useful comparison may include:

- a concrete problem and preserved behavior;
- relevant qualities, principles, and likely change direction;
- viable alternatives, including simple adequate forms;
- original pattern context and paradigm assumptions;
- a small implementation or diagram when it clarifies the choice;
- applicability and important costs where they affect the decision;
- what a reviewer should inspect;
- evidence and unresolved conditions.

This is a menu, not a mandatory page schema.

## Expected outputs

- `docs/research/pattern-comparison-findings.md`: selected scope, source
  connections, comparison results, limitations, and follow-up opportunities.
- `docs/guides/pattern-comparisons.md`: a reader map linking the substantive
  comparisons actually delivered.
- Focused guides under `docs/guides/comparisons/`, named after the chosen
  decision rather than created as placeholders.
- Original runnable examples under `examples/pattern-comparisons/` when needed.
- Source-register and note updates.
- Handoff to the decision-process and human–AI work with accepted claims and
  explicit limits.

## Evidence and acceptance

Document original pattern passages and related paradigm evidence. Keep examples'
behavior and constraints aligned. Verify claimed execution and meaningful
boundary behavior at the smallest appropriate test level.

Human review concerns whether the options are viable, idiomatic, fairly
presented, and useful to choose between. Counts of classes or files alone do
not settle the result.

## Boundaries

- No full GoF rewrite or every-language translation.
- No invented pattern names based on local examples.
- No mandatory use of a pattern in the simplest case.
- No universal ranking of objects, functions, or ADTs.
- No AI recommendation service.
- No empirical superiority claim from a few illustrative examples.

## Planning state

No execution plan is retained. Read the accepted dependencies, propose a bounded
comparison set and evidence approach, and obtain approval before research.