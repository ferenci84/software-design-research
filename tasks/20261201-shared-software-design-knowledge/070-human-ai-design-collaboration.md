# Human–AI Collaboration Using Shared Design Knowledge

Explain how developers and AI can use the same source-grounded material to
establish, implement, and review human-maintainable designs.

## Requirements checklist

### Functional requirements

- [ ] The shared knowledge supports a workflow in which AI can expose viable
      architectural options and a human can understand and choose a direction.
- [ ] The workflow connects the selected design to implementation and review
      using the same principles, vocabulary, and evidence.
- [ ] AI-accessible material can be derived from maintained human-readable
      explanations without becoming a competing source of truth.

### Non-functional requirements

- [ ] The human remains the architectural decision maker and can inspect
      assumptions, uncertainty, and important semantic differences.
- [ ] Claims about improved AI or developer outcomes match actual evidence;
      proposed evaluation is not reported as a completed result.

Parent Task: tasks/20261201-shared-software-design-knowledge/000-main.md

Depends On:

- tasks/20261201-shared-software-design-knowledge/020-principles-and-decision-lenses.md
- tasks/20261201-shared-software-design-knowledge/030-paradigms-and-abstraction.md
- tasks/20261201-shared-software-design-knowledge/040-human-comprehension-and-review.md
- tasks/20261201-shared-software-design-knowledge/050-established-pattern-comparisons.md
- tasks/20261201-shared-software-design-knowledge/060-proportionate-design-decisions.md

## Open questions and material decisions

- Decide whether a small illustrative prompt or context-selection example
  helps the reader. A prompt pack, retrieval backend, benchmark, or integration
  is not assumed.
- If live AI evaluation is proposed, specify the scope, model/version,
  context, costs, privacy, and human review before execution.
- Choose any machine-readable demonstration only after the human-readable
  workflow is clear.

These questions should not understate the goal: enabling AI-assisted design is
central, even though its supporting representations are derived second.

## References

### Start here

1. `docs/project-charter.md`, Purpose, Intended qualities, Agreed direction,
   and Non-goals of the initial program.
2. Parent task, Approved product direction and Dependency and acceptance map.
3. Declared dependency completion evidence and their accepted reader guides.
4. `docs/guides/making-design-decisions.md` and its worked example.
5. `docs/development/evidence-and-review.md`, Claim status, Human review, and
   Acceptance and future formats.
6. `docs/development/research-agenda.md`, Human–AI collaboration and Possible
   later outputs.
7. `sources/source-register.md`, S30–S32 for AI research and comparison leads;
   use S22–S24 only where decision workflow requires them.

Read the relevant completed design explanations, not every source note.
Do not assume the initial AI research leads are already verified.

## Known facts and supporting details

The repository is for people first and deliberately supports AI collaboration.
These are complementary goals, not a reason to postpone AI considerations
until all writing is complete.

The assistant should help identify viable options, make conditions and
consequences inspectable, and support a person's choice. The intended result
is maintainable software, not impressive architecture terminology or a perfect
prompt.

Shared knowledge can reduce vocabulary mismatch between people and assistants.
Whether it improves correctness, review effort, maintainability, or development
outcomes remains a research question.

Local conversation history can motivate process questions. It is not the
primary evidence and must not be required for a reader to understand the result.

## Research questions

### Context and options

- What problem, preserved behavior, constraints, quality goals, and expected
  change should the assistant establish before proposing architecture?
- How should it distinguish approved requirements from inferred preferences?
- How can it offer options that are actually workable under the conditions?
- When is one option sufficient, and when are material alternatives needed?
- How should it include a simpler or unchanged design without using a straw man?

### Shared knowledge use

- What source-backed principle or pattern explanation should be retrieved or
  read for the question?
- How can the assistant identify limits, contradictory sources, and
  paradigm-specific assumptions?
- How can it explain why an idea helps without giving every answer a long
  literature review?
- What can remain a stable instruction versus be selected from project context?

### Human choice and implementation

- What makes the proposed architecture reviewable before code exists?
- How should the person correct assumptions and approve the material design?
- How should the implementation retain visible ownership, behavior selection,
  and contracts?
- How can review establish conformance to the chosen option through behavior
  and boundaries rather than matching pattern names?
- How should material discoveries during implementation return to the human?

### Evaluation

Potential dimensions:

- viable behavior and correctness;
- unnecessary abstraction and redundant policy;
- change and review surface;
- explicit assumptions and quality goals;
- semantic fairness across representations;
- source support;
- the person's ability to understand and choose;
- agreement between approved option and implementation;
- deterministic verification and honest limits.

These are candidate measures, not a fixed benchmark or a validated scoring
rubric. An AI assistant grading its own response does not establish human
understanding.

### Delivery

Consider a small stable instruction plus selected human-readable material,
with source IDs and explicit scope. A giant injected catalog is not the
starting architecture.

Possible later formats include compact summaries, indexes, prompts,
JSON/JSONL, retrieval services, and MCP. They must preserve provenance and
uncertainty without becoming independently edited explanations.

## Expected outputs

- `docs/research/human-ai-design-collaboration.md`: source findings, workflow
  synthesis, uncertainty, and evaluation limits.
- `docs/guides/designing-with-ai.md`: the reader-facing collaboration process.
- One worked collaboration example based on accepted design material.
- A concise future-evaluation proposal if empirical claims remain untested.
- Optional small derived context example only when justified by the plan.
- Source-register and original source-note updates.

Do not add an AI service, provider dependency, agent framework, or automatic
architecture selector as a side effect of this writing task.

## Evidence and acceptance

Verify relevant original studies, versions, methods, and stated outcomes.
Record the exact scope of any live exercise actually performed.

Automate deterministic example and reference checks. Human review should judge
whether the process is understandable, preserves choice, exposes important
uncertainty, and makes the resulting implementation manageable.

The material may be useful without claiming measured improvement. State
unvalidated effectiveness questions as questions.

## Boundaries

- No AI-first rewrite of the shared knowledge.
- No giant prompt as the source of truth.
- No benchmark or product-quality claims without actual evaluation.
- No mandatory provider, model, retrieval system, or MCP interface.
- No private code or conversation publication without authorization.
- No autonomous architectural approval on behalf of the human.

## Planning state

No execution plan is retained. Once dependencies are accepted, propose the
source investigation, worked collaboration, and any bounded evaluation for
approval.