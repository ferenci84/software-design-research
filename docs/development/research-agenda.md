# Research Agenda and Retained Directions

Status: substantive research handoff. This page preserves questions and
possibilities; it does not add requirements to task checklists.

## Core direction

The purpose is shared knowledge for developers establishing software designs
with AI that remain maintainable by humans. The material should help a person
understand and choose among viable designs and review the resulting code.

Start with established literature. Patterns are useful, but a flat catalog
cannot establish why an architecture is appropriate. Higher-level principles,
software qualities, decision lenses, paradigms, and concrete forms are needed.

## 1. Principles and decision lenses

Investigate information hiding; local reasoning; cohesion and coupling; state,
identity, lifetime, and effects; behavioral contracts; composition; separation
of policy and mechanism; change locality; and proportionate flexibility.

Concrete questions:

- Which decisions should a module hide, and which execution relationships
  should remain visible?
- When does reducing repeated code improve maintainability, and when does it
  create a new language or abstraction that costs more to review?
- What does an abstraction let a reviewer ignore safely?
- Is the design optimized for realistic future change or speculative
  variation?
- What remains easy to change without redesigning stable code?
- Can the component's role be understood from its public entry point?

Possible sources include Parnas, Liskov and Wing, Ousterhout, Hughes, SICP,
Hickey, Moseley and Marks, and Hanson and Sussman. The source register
distinguishes checked entries from leads.

The higher layer should not become a universal scoring system. A review lens
can identify a cost without settling whether it is acceptable.

## 2. Paradigms and semantic representation

Compare OO, functional, procedural/module, algebraic-data-type, data-oriented,
and actor/message-oriented approaches at the level relevant to a decision.
The first work need not survey every paradigm exhaustively.

Specific questions include:

- A closure and an object can both encapsulate state. What observable contract,
  identity, lifetime, aliasing, and concurrency assumptions make their uses
  comparable?
- A stateless object and a set of functions can organize similar behavior.
  Which effects and dependencies prevent the functions from being pure?
- How do higher-order functions compose behavior without eliminating the need
  for contracts?
- How do objects and abstract data types differ in extension direction?
- How does a language's support for exhaustive matching, modules, generic
  functions, interfaces, or effect handling change the available choices?
- When is a purported universal pattern actually compensation for a missing
  language feature?

Treat cross-paradigm parallels as bounded comparisons. Avoid both claims that
every paradigm is equivalent and claims that useful principles cannot cross
paradigm boundaries.

## 3. Established pattern studies

### Strategy: the first pilot

Study an established interchangeable-behavior problem through an object,
function argument, configured closure, dispatch table, and a straightforward
conditional where appropriate.

Questions:

- Does behavior vary independently from the caller?
- Does the strategy require identity, state, several coordinated operations,
  or resource ownership?
- Where is selection visible?
- What extra indirection does the design introduce?
- How does a reader discover what executes?
- What changes when a strategy is added, selected, configured, or removed?
- Is the simpler representation already sufficient?

The pilot should test the writing and review structure, not prove one
representation universally best.

### State

Compare State objects, tagged state plus reducer, transition tables, and
actor behavior where the semantics genuinely overlap.

Examine the complete state space, valid transitions, impossible states,
ownership, history, effects, cancellation, failure, and observability.
Some can remain outside a bounded first example, but exclusions must be clear.

### Visitor, Interpreter, and Fold

Investigate new variants versus new operations, traversal ownership,
exhaustiveness, and where implementations are distributed. A fold, Visitor,
and Interpreter are not interchangeable labels for all uses.

### Further established families

- Command versus closure/thunk/data interpreted later.
- Decorator versus higher-order composition and middleware.
- Adapter versus mapping function and boundary module.
- Observer versus event stream and subscription management.
- Iterator versus generator and lazy sequence.
- Null Object versus Option/Maybe and explicit result values.
- Dependency injection and composition roots, using functions and objects.

These are bounded candidate studies. Completing every family is not required
before the first useful reader-facing material can exist.

## 4. Human comprehension and architectural review

Investigate Cognitive Dimensions and relevant program-comprehension, API-use,
and code-review research. Candidate lenses include hidden dependencies,
viscosity, role expressiveness, visibility, premature commitment, consistency,
and demanding mental operations.

Possible architectural review questions:

- How many concepts or locations are needed to trace one behavior?
- Is callback registration close to the definition that gives it meaning?
- Can configuration keys be understood at their interpretation boundary?
- Does tooling make definitions and call paths discoverable?
- Is a change localized because responsibilities align, or merely because
  everything is in one file?
- Do declarative data, ordinary code, types, and validation tell a coherent
  story about what is supported?
- What does an abstraction require a reviewer to trust?

Do not turn file counts, function length, class count, or test count into
universal proxies for comprehension.

Human readability matters even when AI writes most code. The resulting design
must remain explainable, reviewable, and maintainable by developers.

## 5. A proportionate decision process

Investigate what can be learned from quality scenarios, ADD, ATAM, ADRs, and
architectural fitness functions without transplanting an enterprise process
into every small change.

An option review might establish:

1. the problem and preserved behavior;
2. the constraints and relevant quality goals;
3. expected directions of change;
4. viable options, including the simplest adequate design;
5. material reasons for a choice;
6. assumptions and risks;
7. decisive verification and human review;
8. a trigger for revisiting the decision.

This is a hypothesis to examine, not a mandated eight-step workflow.

Distinguish research evidence from project authorization. A project ADR selects
an option under its conditions; it does not establish a reusable principle.

## 6. Human–AI collaboration

Shared knowledge should help an assistant propose viable options and make its
reasoning inspectable. It should help the person correct assumptions, compare
scope and change surface, approve a direction, and review the implementation.

Questions:

- What compact project context is needed before recommending a design?
- How should the assistant distinguish constraints from unapproved preferences?
- How can it retrieve relevant principles without forcing familiar patterns?
- How should it reveal uncertainty, semantic limits, and unresolved choices?
- What makes an implementation match the approved option rather than merely
  resemble its terminology?
- How can a person review it without reconstructing a hidden framework?
- What evidence would support a claim that the shared material improves
  collaboration or outcomes?

Candidate evaluation dimensions include correctness, unnecessary complexity,
redundant policy, review effort, explanation clarity, executable behavior,
source support, and conformance between approved design and code.

Do not assume model self-evaluation or user enthusiasm establishes improvement.
Model/version/prompt/context differences should be recorded in actual studies.

## Cross-cutting evidence

Every subject applies the [evidence guide](evidence-and-review.md) and updates
the [source register](../../sources/source-register.md) as needed.

Preserve original claims, authorial advice, empirical results, project synthesis,
and uncertainty separately. Source work is part of the subject, not a final
task that can repair unsupported conclusions afterward.

## Useful neighboring bodies of work

- Fowler's pattern and refactoring collections can inform terminology and
  change-oriented examples.
- Enterprise Integration Patterns and distributed-system patterns can supply
  examples of related patterns and context, without setting the initial scale.
- AOSA and 500 Lines or Less can support inspectable cases.
- PatternPedia and architectural-knowledge research can inform relationships
  between concepts, if a structured index later becomes useful.
- MADR can inform decision recording.
- C4 can inform appropriately scaled diagrams.
- Diátaxis can inform reader needs and documentation roles.
- Modern catalogs, cloud guidance, and AI-facing recommendation products are
  comparison resources; popularity and a polished interface do not establish
  the soundness of their advice.

## Possible later outputs

Retain these possibilities without making them initial deliverables:

- a maintained human-readable design handbook;
- topic explanations, comparative guides, exercises, and real cases;
- a browsable catalog or pattern language within the larger material;
- articles or a book derived from the maintained sources;
- an offline reading pack or EPUB;
- searchable metadata, JSON/JSONL, or compact cards;
- context selection or retrieval aids;
- system-message resources and collaboration prompts;
- an MCP interface or another integration;
- executable examples and evaluation cases;
- selected subsets usable in other projects.

Do not create parallel editable explanations for each output format. Avoid
choosing a static-site engine, vector store, graph database, or AI provider
before a demonstrated reader or workflow need.

## Directions deliberately not adopted

| Earlier possibility | Current boundary |
|---|---|
| Recent project changes as the main pattern source | Start with established documented work; local experience is later case material |
| A flat pattern catalog as the project definition | Patterns sit within principles, qualities, paradigms, and decisions |
| AI-first source material or a giant system prompt | Human-readable sources first; AI collaboration remains a central purpose |
| Evidence collection as an independent research topic | Apply it within every topic, with one shared guide |
| Repository structure as a research workstream | Treat organization as enabling contributor practice |
| One mandatory page schema | Use only the structure needed by a reader and the question |
| Building every future publication/integration now | Retain possibilities; validate one research pilot first |
| Automatic pattern recommendation as the initial product | Support human architectural choice and review |

## Next research boundary

The Strategy pilot comes first. Its reviewer should judge fair alternatives,
source support, semantic scope, usefulness to a developer, and reading effort.
Only after that checkpoint should broader assignments execute.