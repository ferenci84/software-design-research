# Conceptual Framework

Status: working research organization. The charter is approved direction;
relationships and detailed interpretations below remain research questions
until source-supported work establishes them.

## Layers

```text
Developer problem and desired software qualities
        ↓
Design principles
        ↓
Decision lenses and constraints
        ↓
Paradigms and semantic models
        ↓
Established patterns and alternatives
        ↓
Language-specific implementations
        ↓
Cases, project decisions, and verification
```

This is a reading and reasoning aid, not a required execution pipeline.
Evidence can cause a question at one level to change an assumption at another.

## Distinct concepts

| Concept | Question answered |
|---|---|
| Quality or goal | What should the software or development experience achieve? |
| Principle | What general reasoning helps pursue that goal? |
| Decision lens | What aspect of the situation should be examined now? |
| Paradigm or semantic model | What forms of data, behavior, state, and composition are available? |
| Pattern | What documented recurring structure may address the problem? |
| Technique | What local implementation method realizes part of an option? |
| Case | What happened in an actual or controlled example? |
| Decision | Why did this project select an option under these conditions? |
| Verification | What evidence establishes an asserted property? |

Do not turn every technique, good property, or project decision into a pattern.

## Candidate principle areas

These are source-led research directions, not finished explanations:

- information hiding and decisions likely to change;
- modularity, cohesion, coupling, and local reasoning;
- state ownership, identity, lifetime, mutation, and effects;
- visibility of dependencies and control flow;
- policy/mechanism and decision/coordination boundaries;
- behavioral contracts and substitution;
- composition and the location of variation;
- expected change direction and extension cost;
- accidental complexity, entanglement, and premature abstraction;
- proportionate flexibility and reversible decisions.

Source entry points are in the [register](../../sources/source-register.md):
S01–S13 for the foundational set and S14–S20 for quality and communication.

## Human review lenses

A design review may ask:

- What is the component for, and can its role be inferred from its interface?
- What must a reader know before understanding one behavior?
- Which dependencies are explicit, and which are discovered only at runtime?
- Who owns state, effects, resource lifetime, and failures?
- Where is behavior selected, and where does it execute?
- What conceptual change causes edits in several places?
- Which parts repeat policy, and which only resemble each other syntactically?
- What variation is expected rather than merely possible?
- How much indirection is introduced, and what does it buy?
- Can a public contract be understood without reconstructing the framework?
- Can ordinary changes be reviewed without learning every subsystem?
- What evidence would disprove the reason for selecting this design?

The appropriate questions depend on context. The project should investigate
their usefulness rather than adopt them as an exhaustive checklist.

## Working comparison vocabulary

Useful dimensions include understandability, local reasoning, visible
dependencies, role clarity, state ownership, change locality, change viscosity,
conceptual count, indirection depth, duplicated policy, test isolation,
failure locality, extensibility direction, operational constraints, and
reversibility.

These dimensions are not interchangeable. Fewer files can improve visibility
while increasing coupling. Repeated syntax can be simpler than a premature
abstraction. A uniform callback interface can make substitution easier while
hiding when behavior runs. Do not collapse them into one complexity score.

## Paradigm questions

Research should separate:

1. the behavior a caller observes;
2. the state and effects an implementation owns;
3. the available representation and composition mechanisms;
4. the changes the design makes easy or difficult;
5. language and runtime restrictions.

Candidate comparisons include:

| Design intent | Forms to investigate |
|---|---|
| Supply interchangeable behavior | Strategy object, function argument, closure, dispatch table |
| Encapsulate local state | Object instance, closure environment, module instance, actor |
| Group stateless operations | Module, namespaced functions, stateless object |
| Represent alternatives | Subtyping, tagged union, algebraic data type |
| Express state transitions | State objects, reducer, transition table, actor behavior |
| Add behavior around behavior | Decorator, higher-order function, middleware |
| Delay a computation or action | Command object, thunk, closure, data interpreted later |
| Traverse and interpret structure | Visitor, interpreter, fold, iterator, pattern matching |
| Represent absence | Null Object, Option/Maybe, explicit result type |
| Translate an external vocabulary | Adapter object, mapping function, module boundary |

These are comparisons, not claims that all forms are semantically identical.
Object identity, aliasing, mutable captures, exceptions, external effects,
resource ownership, concurrency, and extension mechanisms may distinguish them.
Pure function is a behavioral property, not a synonym for no instance fields.

## Connection to established patterns

The pattern name is a navigation aid. A useful explanation connects the pattern
to a problem and the qualities that matter, then shows applicable forms.

For Strategy, investigate when passing a function already expresses the needed
variation and when identity, shared state, or several operations make a
different representation useful.

For State, investigate whether the full state space and valid transitions can
be inspected, and whether effects obscure the transition rules.

For Visitor and related interpretations, investigate the direction of change:
new operations over existing variants versus new variants with existing
operations. Do not imply that changing representation removes every extension
trade-off.

## Human–AI collaboration

The shared material should help both participants name and investigate the
same question. An AI assistant can propose alternatives, identify source-backed
ideas, expose assumptions, and implement or test a selected design. A person
should be able to understand the options and retain the architectural choice.

Human readability is a quality of the material. Collaboratively establishing
human-maintainable designs is part of the project's purpose.

Human-readable sources should remain primary. Search indexes, compact cards,
prompt resources, or machine-readable exports may be derived later without
becoming independent editable explanations.

## Validation and revision

The Strategy pilot tests this organization using one bounded comparison.
It should identify missing concepts, irrelevant headings, unsupported
generalizations, and excessive reading effort.

Broader research may revise the layers and vocabulary. Preserve the charter's
intent while avoiding a rigid page schema that forces every subject into the
same structure.