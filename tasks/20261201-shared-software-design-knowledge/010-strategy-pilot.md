# Strategy as a First Design Comparison

Produce the first source-supported study and reader guide to test whether the
project's structure helps a developer compare and review designs with AI.

## Requirements checklist

### Functional requirements

- [ ] A bounded Strategy study connects a concrete design choice to established
      pattern intent, relevant principles, and plausible representations.
- [ ] A reader can recognize when an object, function, configured closure, or
      simpler adequate form fits the chosen problem and which assumptions matter.
- [ ] The result supports human choice and review without prescribing one
      representation universally.

### Non-functional requirements

- [ ] Established sources carry foundational claims, with the repository's
      synthesis and untested ideas identified separately.
- [ ] The owner confirms the pilot is useful and proportionate before the
      broader research program executes.

Parent Task: tasks/20261201-shared-software-design-knowledge/000-main.md

## Open questions and decisions

- Choose the pilot language or languages when proposing the plan.
- Choose a small authentic problem whose behavior can be kept constant across
  alternatives. It must not be a disguised requirement to reproduce another
  project's recent implementation.
- Decide which source passages are essential and how to obtain legitimate
  access. If GoF access is blocked, report the gap; do not silently substitute
  a summary as though the original was reviewed.

These are planning decisions, not authorization to start the research.

## References

### Start here

1. Parent task, sections Requirements checklist through First checkpoint,
   Expected outputs, and Scope boundaries.
2. `docs/project-charter.md`, Purpose, Intended qualities, Agreed direction,
   and Current state.
3. `docs/development/evidence-and-review.md`, in full.
4. `docs/development/research-agenda.md`, Strategy: the first pilot.
5. `docs/development/conceptual-framework.md`, Human review lenses,
   Paradigm questions, and Connection to established patterns.
6. `sources/source-register.md`, S14 GoF, S15 Norvig, S03 Hughes, S02 Cook,
   then S01 Parnas and S04 SICP only for the specific claims required.

Do not read all sources or other tasks before forming the bounded pilot plan.
Follow original-source references needed for the chosen question.

## Known facts and supporting details

The repository's purpose is collaborative human-maintainable design, not
pattern application as a goal in itself. Human-centered writing and
cross-paradigm fairness are qualities to test in the pilot.

Strategy is an established pattern to investigate. The project's comparison
of Strategy objects with functions, closures, dispatch, or conditionals is
unfinished research and should not be presented as a proven taxonomy.

The pilot should keep the behavior and constraints constant across alternatives.
Do not give a plain function fewer responsibilities, or give an object a large
unnecessary framework, to manufacture an apparent winner.

State, identity, lifetime, coordinated operations, effects, and selection may
make alternatives meaningfully different. Those conditions are part of the
question, not optional footnotes to a claim of equivalence.

## Research questions

### Pattern and principle connection

- What is the documented intent and applicability of Strategy?
- Which responsibilities vary independently from the caller?
- How do information hiding, substitution, composition, and local reasoning
  help explain its applicability?
- When is introducing a variation boundary unnecessary?

### Representations

Consider a Strategy object, function argument, configured closure, dispatch
table, and a direct conditional only when they are viable for the chosen case.

- Is one operation sufficient, or must several operations share invariants?
- Does a strategy require identity, internal state, configuration, cleanup,
  or dependency ownership?
- What can the caller observe?
- What are the language-specific costs and guarantees?
- Can tests establish the selected common behavior without implying universal
  semantic equivalence?

### Human decision and review

- Where is selection visible?
- Can a reviewer discover which behavior will execute?
- How much code, context, and indirection must be followed?
- Which edits are required to add or change a strategy?
- Does the abstraction reduce repeated policy or only move syntax?
- What would cause the chosen design to be reconsidered?

## Expected outputs and destinations

- `docs/research/strategy-pilot.md`: question, source passages, observations,
  synthesis, alternatives, limitations, and research feedback.
- `docs/guides/strategy-choices.md`: a self-contained reader-facing comparison
  grounded in the completed study.
- `examples/strategy/`: only the original executable examples and checks
  justified by the plan.
- Source notes under `sources/notes/` where source-specific detail would
  otherwise obscure findings.
- Corrections to the source register, conceptual framework, evidence guide,
  and relevant agenda sections when the pilot exposes a concrete issue.
- A checkpoint record in this task that separates automated evidence from the
  owner's judgments.

The research report may link tasks and internal progress. The reader guide must
explain the subject without task IDs, checkpoints, or an originating conversation.

## Acceptance evidence

Deterministic evidence should establish any runnable example's claimed behavior,
source locators, local links, and consistency between example and explanation.
Use focused verification rather than a large test framework by default.

Human review should judge:

- whether the options are fair and realistic;
- whether the principles explain the decision rather than decorate it;
- whether semantic differences are represented honestly;
- whether a person can choose and review a design from the material;
- whether the reading structure and length are proportionate.

Only the owner can mark the pilot checkpoint complete. A generated checklist
or agent review is not that confirmation.

## Boundaries

- Do not survey every pattern or paradigm.
- Do not establish a general recommendation engine or numeric ranking.
- Do not use a recent local architecture as the primary source.
- Do not assert AI outcome improvements from the quality of this one guide.
- Do not expand an example with speculative capabilities merely to make
  abstraction look necessary.
- Do not start the broader children before the pilot checkpoint.

## Continuation and planning state

No execution plan exists yet. The next agent should read the ordered inputs,
inspect only enough source material to propose a bounded research design, and
present the complete plan for approval.

The plan is replaceable. The background, questions, sources, expected outputs,
and scope above must remain useful if the plan is removed.