# Shared Software Design Knowledge

Develop source-grounded material that helps developers establish and evolve
software designs with AI while keeping those designs maintainable by humans.

## Requirements checklist

### Functional requirements

- [ ] Shared material connects developer problems and software qualities to
      principles, paradigms, established patterns, and concrete design choices.
- [ ] Readers can compare relevant representations across paradigms and
      languages without treating superficial similarity as semantic equivalence.
- [ ] The material helps a developer choose, understand, and review viable
      designs with AI, including simpler adequate options.
- [ ] A source-supported Strategy pilot establishes a useful first reader
      experience before broader research is executed.

### Non-functional requirements

- [ ] Established documented knowledge is the primary foundation; source
      claims, synthesis, hypotheses, examples, and decisions remain distinguishable.
- [ ] Material is readable and useful to people and remains independent of
      this repository's originating conversation or another project's files.
- [ ] AI accessibility is derived from maintained human-readable knowledge
      while AI collaboration remains central to the purpose.

## Scope and ownership

The initial emphasis is small and medium software structures: abstraction
boundaries, behavior substitution, state, effects, dependencies, composition,
expected change, and reviewability.

The conceptual framework is a working organization. It must not be used to
manufacture a conclusion or require every document to have the same shape.

Evidence practices apply inside all children. Repository organization supports
the program and is not an independent research topic.

## Open requirement questions and owner decisions

- The owner has not chosen a license for original material.
- The pilot's implementation language or languages remain to be chosen when
  its plan is proposed.
- The final publishing format remains open. Articles, a book, exports, prompt
  packs, or integrations are possible future outputs, not initial requirements.

Do not expand the program to resolve a future publishing concern that does not
affect the current research.

## References

### Start here

1. `docs/project-charter.md`, sections Purpose through Scope, then Current state
   and Open owner decisions.
2. `docs/development/conceptual-framework.md`, sections Layers, Distinct
   concepts, Human review lenses, Paradigm questions, and Human–AI collaboration.
3. `docs/development/evidence-and-review.md`, in full.
4. `docs/development/research-agenda.md`, sections Core direction, the assigned
   research topic, Cross-cutting evidence, and Next research boundary.
5. The assigned child and its declared dependencies.
6. Only the source-register entries named by that child initially.

Headings are deliberately used as bounded locators. Each reference tells a
continuing agent what to read and why, without coupling it to volatile line
numbers.

## Known facts and supporting details

### Approved product direction

- Human-maintainable design with AI is the purpose.
- Human-centered writing is a quality of the material, not the whole purpose.
- Patterns are one layer under principles, qualities, and decision context.
- Established work should be examined before naming new patterns.
- An object, closure, module, or function may express related intent while
  differing in state, identity, lifetime, effects, and extension mechanisms.
- Humans and AI should use shared concepts rather than separate competing
  explanations.
- A person should be able to choose an option and review implementation
  conformance rather than accept opaque architecture suggestions.
- Discussion examples and local experience are research prompts, not evidence.

### Research and writing state

The repository foundation preserves source leads and questions. It is not a
completed literature review. A source's registered presence does not establish
full-text access, endorsement, or claim support.

No research execution plan is currently approved. Creating these files did not
authorize execution of the children. Before work starts, propose a complete
plan for the selected child.

### First checkpoint

The first acceptable result is a Strategy comparison grounded in documented
Strategy, abstraction, and composition concepts. It should test whether the
framework helps a reader make a decision.

After automated verification and source checks, the owner reviews judgment:
fair options, appropriate semantic boundaries, useful explanation, and reading
burden. The reviewed result and explicit checkpoint approval are prerequisites
for broader work.

Later research tasks can develop focused reader guides as evidence permits.
They need not wait for an encyclopedia to be complete.

## Subtasks

- [ ] `tasks/20261201-shared-software-design-knowledge/010-strategy-pilot.md`
- [ ] `tasks/20261201-shared-software-design-knowledge/020-principles-and-decision-lenses.md`
- [ ] `tasks/20261201-shared-software-design-knowledge/030-paradigms-and-abstraction.md`
- [ ] `tasks/20261201-shared-software-design-knowledge/040-human-comprehension-and-review.md`
- [ ] `tasks/20261201-shared-software-design-knowledge/050-established-pattern-comparisons.md`
- [ ] `tasks/20261201-shared-software-design-knowledge/060-proportionate-design-decisions.md`
- [ ] `tasks/20261201-shared-software-design-knowledge/070-human-ai-design-collaboration.md`

## Dependency and acceptance map

| Parent outcome | Owning delivery and decisive evidence |
|---|---|
| Connected principles, paradigms, and patterns | 020 establishes principles; 030 distinguishes representations; 050 demonstrates their connection in bounded comparisons |
| Honest cross-paradigm comparison | 030 owns semantic distinctions; 050 applies them to original examples and established patterns |
| Human choice and review with AI | 040 supplies comprehension evidence; 060 shapes the decision workflow; 070 integrates shared knowledge into human–AI collaboration |
| Useful first result | 010 owns the source-supported Strategy study and the owner's human checkpoint |
| Evidence and conversational independence | Every child applies the shared evidence guide; each handoff identifies inputs and output ownership |

020, 030, and 040 may proceed independently after the pilot checkpoint and
their own plan approvals. They must publish outputs before dependent synthesis
claims them. 050 depends on those three; 060 depends on the principle,
comprehension, and pattern work; 070 follows the combined decision foundation.

Child numbering expresses a convenient reading sequence. Declared dependencies,
not filenames alone, control permitted execution.

## Expected outputs

- Original source notes under `sources/notes/` when useful.
- Research findings under the exact `docs/research/` path owned by a child.
- Source-supported reader guides under `docs/guides/` when a child produces
  an accepted useful explanation.
- Small original examples under the assigned `examples/` path when behavior
  is claimed or comparison needs runnable code.
- Source-register and relevant framework corrections as evidence develops.
- Task evidence that separates deterministic checks from human judgment.

Create these directories only as substantive files are produced. Do not copy
full sources or raw downloads into them.

## Scope boundaries

- No full GoF catalog rewrite.
- No new pattern taxonomy based mainly on one project's experience.
- No mandatory choice of OOP, FP, language, runtime, or AI provider.
- No requirement that every decision compare a fixed number of options.
- No broad benchmark or claim of improved AI outcomes without actual study.
- No retrieval backend, MCP service, website, or book production in this program.
- No license selection without an owner decision.
- No implementation plan is retained here; each child must propose its own
  plan when authorized.