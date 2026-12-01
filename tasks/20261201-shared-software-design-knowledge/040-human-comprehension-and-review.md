# Human Comprehension and Architectural Review

Establish evidence-informed ways to examine whether a design can be understood,
reviewed, and maintained by people, including when AI produces the code.

## Requirements checklist

### Functional requirements

- [ ] The material connects comprehension and review concerns to concrete
      architectural features and developer questions.
- [ ] Readers can distinguish useful review lenses from unsupported proxy
      metrics or universal readability rules.
- [ ] The findings support human evaluation of architectural options and
      implementations without requiring a heavyweight process.

### Non-functional requirements

- [ ] Conceptual frameworks, empirical findings, practitioner observations, and
      project hypotheses remain distinguishable.
- [ ] Human review remains focused on judgment; deterministic properties are
      verified through appropriate automated evidence.

Parent Task: tasks/20261201-shared-software-design-knowledge/000-main.md

Depends On:
tasks/20261201-shared-software-design-knowledge/010-strategy-pilot.md

## Open questions

The initial research may use Cognitive Dimensions as a starting vocabulary.
It must investigate whether and how the dimensions transfer from notations and
tools to the architectural choices studied here.

Do not promise a comprehensive systematic literature review or a new human
experiment by default. Choose a bounded evidence-gathering approach in the plan.

## References

### Start here

1. Parent task, Requirements checklist, First checkpoint, and Scope boundaries.
2. Dependency's confirmed checkpoint, then
   `docs/research/strategy-pilot.md`, including feedback on reading effort.
3. `docs/development/evidence-and-review.md`, especially Claim status,
   Synthesis and disagreement, and Human review.
4. `docs/development/research-agenda.md`, Human comprehension and architectural
   review.
5. `docs/development/conceptual-framework.md`, Human review lenses and Working
   comparison vocabulary.
6. `sources/source-register.md`, S06 first; then relevant passages in S01,
   S08, S09, S16, and S25.

Discover primary program-comprehension, API-use, and code-review studies as the
questions require. Register them before relying on them.

## Known facts and supporting details

Human-maintainable designs are the product outcome, and human-centered writing
is a desired quality. Neither is established by compact code, many tests, or
a visually neat architecture diagram.

The project wants AI assistance to produce architectures a person can choose,
inspect, and maintain. Opaque configuration semantics, hidden callbacks, and
indirect execution are useful research prompts because they affect discovery;
they are not evidence that all callback-based systems are poor designs.

Different concerns can conflict: moving code together may improve visibility
while reducing independent ownership, and extracting a helper may remove
duplication while increasing the reader's navigation burden.

## Candidate lenses to investigate

- Hidden dependencies.
- Viscosity: effort to make a conceptually small change.
- Role expressiveness: whether a component's purpose can be inferred.
- Visibility: whether relevant material can be inspected together.
- Premature commitment.
- Consistency of related concepts.
- Demanding mental operations.
- Indirection and call-path discovery.
- State and effect visibility.
- Conceptual versus syntactic duplication.
- Reading order, documentation, examples, and tooling support.

Establish original definitions before adapting vocabulary. New project-specific
interpretations should be labeled as synthesis.

## Research questions

### Reading and navigation

- What does a reviewer have to locate to explain one behavior?
- How do naming, contracts, types, construction, and callback registration
  expose or hide roles?
- What can documentation compensate for, and what is better made explicit in
  executable structure?
- Can tool-assisted navigation reduce a real comprehension burden?

### Change and maintenance

- Which changes reveal scattered responsibility or duplicated policy?
- What is the cost of a new abstraction or local mini-language?
- When is locality misleading because stable and unstable concerns are mixed?
- Which questions expose excessive framework knowledge required for a small
  feature?

### Evidence

- Which claims have empirical support, and under which subjects, tasks,
  languages, and tools?
- Which are useful conceptual frameworks rather than measured effects?
- What can examples demonstrate without pretending to measure cognition?
- How should uncertainty be communicated to a reader or AI assistant?

### Review process

- Which judgments should remain with a person?
- Which checks can be automated and should not be repeated manually?
- How can a short review expose important architecture assumptions without
  forcing an exhaustive checklist?

## Expected outputs

- `docs/research/human-comprehension-and-review.md`: evidence, applicability,
  limitations, and synthesis.
- `docs/guides/reviewing-designs.md`: proportionate questions with concrete
  examples and no claim that a checklist proves maintainability.
- Source-register and original source-note additions.
- Focused updates to shared terminology when evidence clarifies it.
- A handoff for the decision-process and human–AI tasks separating supported
  review criteria from proposed future measurements.

This task owns the comprehension basis. The decision-process task owns the
overall choice workflow; the human–AI task owns the collaborative adaptation.

## Acceptance evidence

Precise source locators, scope-aware synthesis, and faithful interpretation are
required to support findings. Link and example checks should be automated.

Human judgment should assess relevance, clarity, proportionality, fairness, and
whether the questions expose real design concerns. A full controlled experiment
is not implied unless the approved plan requires one.

## Boundaries

- No fixed maximum function length, class count, or file count as a universal
  readability rule.
- No claim that less code means less cognitive complexity.
- No invented empirical results or circular AI-only validation.
- No requirement to build a new developer tool or measurement service.
- No publication of private code-review or user-study material without approval.

## Planning state

No execution plan exists. After the pilot checkpoint, propose the bounded
research questions, source strategy, and reader result for approval.