# A Proportionate Software Design Decision Process

Develop a practical way for developers to examine options, choose a design,
and verify it without imposing enterprise architecture ceremony on small work.

## Requirements checklist

### Functional requirements

- [ ] A source-supported process helps readers connect a problem, constraints,
      quality goals, and viable design options.
- [ ] The process supports a human choice and a clear basis for reviewing
      whether the implementation matches it.
- [ ] The process is proportionate to the decision and can preserve simple
      solutions, uncertainty, and later reconsideration.

### Non-functional requirements

- [ ] Adaptations of established methods are labeled as adaptations rather
      than presented as those methods in full.
- [ ] Deterministic evidence and human judgment have distinct roles and
      project decisions do not become universal pattern claims.

Parent Task: tasks/20261201-shared-software-design-knowledge/000-main.md

Depends On:

- tasks/20261201-shared-software-design-knowledge/020-principles-and-decision-lenses.md
- tasks/20261201-shared-software-design-knowledge/040-human-comprehension-and-review.md
- tasks/20261201-shared-software-design-knowledge/050-established-pattern-comparisons.md

## Open questions

Decide what minimum structure helps with a small material design choice and
when a fuller decision record is useful. Do not require an ADR for every edit.

The process may be one guide with short examples; separate templates or a tool
are optional only if the approved plan establishes a concrete need.

## References

### Start here

1. Parent task, Requirements checklist, Approved product direction, and
   Scope boundaries.
2. Dependencies and their completion evidence.
3. `docs/guides/reasoning-about-design.md`,
   `docs/guides/reviewing-designs.md`, and
   `docs/guides/pattern-comparisons.md`, then the accepted pilot.
4. `docs/development/evidence-and-review.md`, in full.
5. `docs/development/research-agenda.md`, A proportionate decision process.
6. `sources/source-register.md`, S19–S24; use the exact ADD, ATAM, MADR,
   or fitness-function material required by the proposed adaptation.
7. `docs/research/paradigms-and-abstraction.md` when a comparison depends
   on semantic distinctions.

## Known facts and supporting details

Established architecture methods address quality-driven design and evaluation,
while ADRs preserve a project's choice and rationale. The project needs to
investigate a lighter process appropriate to small and medium structures.

The process should help a human choose, not generate a pattern name
automatically. It should not manufacture alternatives when constraints make
only one viable.

The human-comprehension task owns source-supported review lenses. This task
owns how those lenses participate in a decision and handoff.

The pattern task's examples provide real material for a worked decision.
Use them rather than inventing unrelated toy problems solely to exercise a
template.

## Research questions

### Establish the decision

- What is the actual problem, and what behavior must be preserved?
- Which conditions are hard constraints and which are preferences?
- Which quality goals matter enough to influence the architecture?
- Which future changes are realistic?
- Which choices remain reversible?

### Compare options

- What are the viable representations under the conditions?
- When should “keep the current design” or “use no extra abstraction” be
  considered?
- How should expected edits, ownership, runtime behavior, dependency visibility,
  and review burden be described?
- Which assumptions could make an option cease to fit?
- How can a comparison stay concrete without pretending to quantify every
  quality?

### Decide and record

- What does the human need before approving a material choice?
- What should be recorded to avoid repeating the same reasoning?
- When is a concise explanation sufficient versus a durable decision record?
- How should rejected alternatives remain understandable without becoming
  excessive history?

### Verify and revisit

- Which properties can be tested, inspected, or measured deterministically?
- Which remain human judgments?
- What would an architectural fitness function actually establish?
- What trigger should cause the project to reconsider the decision?
- How can implementation conformance be checked through the public path rather
  than by matching internal names?

## Working process to examine

The agenda proposes identifying the problem, constraints, qualities, expected
change, viable options, decision, evidence, and revisit trigger.

Treat that as a starting hypothesis. Research may merge, omit, or reorder
elements. The desired outcome is useful judgment, not compliance with eight
mandatory steps.

## Expected outputs

- `docs/research/design-decision-process.md`: source review, adaptation
  rationale, limits, and findings.
- `docs/guides/making-design-decisions.md`: a self-contained proportionate
  process for developers.
- A worked decision using accepted pattern-comparison material.
- A small optional template only if justified; do not build a generator.
- Source-register updates and original notes.
- A handoff to human–AI collaboration that names what the process expects
  the person and assistant to contribute.

## Evidence and acceptance

Trace method-specific concepts to the original work. Show the proposed process
through a concrete decision, preserving the conditions and alternatives.

Automate runnable-example and document consistency checks where appropriate.
Do not count form completion as evidence that the design is good.

Human review concerns proportionality, relevance, decision clarity, realistic
options, and whether the record helps future review without excessive ceremony.

## Boundaries

- No complete ATAM replacement or claimed equivalent effectiveness.
- No mandatory ADR for routine local changes.
- No universal design ranking or complexity number.
- No workflow engine, decision recommender, or documentation generator.
- No conflation of research evidence with owner authorization.

## Planning state

No execution plan is retained. After dependencies complete, propose the
bounded adaptation, worked example, and reader workflow for approval.