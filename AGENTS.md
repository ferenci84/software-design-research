# Contributor and Agent Guidance

This is an independent research and writing project. Its context must be
available in this repository; do not assume access to another project or a
prior conversation.

## Start here

For any work, read in order:

1. `README.md`
2. `docs/project-charter.md`
3. The assigned task, its parent, and declared dependencies.
4. `docs/development/evidence-and-review.md`
5. The task's bounded, ordered references.

Read only source-register entries and additional files relevant to the
assignment. Avoid loading the entire research corpus by default.

## Research boundaries

- Start with established, documented principles and patterns.
- Distinguish original source claims, research findings, project synthesis,
  hypotheses, examples, and decisions.
- A publisher page or abstract does not establish that the full work was read.
- Do not use another agent's summary as a replacement for a source.
- Do not infer universal semantic equivalence from similar syntax.
- Do not treat an object without fields as automatically pure, or a closure
  with state as automatically referentially transparent.
- Explain the problem and relevant qualities before choosing named patterns.
- Preserve simple designs as viable options.
- Do not manufacture equally strong alternatives when evidence rules one out.
- Keep human comprehension central and human architectural decisions explicit.
- Do not create a new pattern name from one local implementation.
- Do not make a particular language, framework, or AI provider the default
  architecture of this project.

## File ownership

- `docs/project-charter.md` owns project purpose and approved boundaries.
- `docs/development/conceptual-framework.md` owns the current working
  organization of concepts; it is not a validated design theory.
- `docs/development/research-agenda.md` preserves research questions and
  possibilities, not additional completion requirements.
- `docs/development/evidence-and-review.md` owns shared research practices.
- `sources/source-register.md` owns bibliographic IDs and source access status.
- `sources/notes/` may contain substantive original source notes when research
  creates them. Do not create empty files in advance.
- `docs/research/` may contain maintained findings as tasks produce them.
- `docs/guides/` may contain reviewed reader guidance after research supports it.
- `examples/` may contain small original executable examples when justified.
- `artifacts/` contains ignored downloads, scratch experiments, traces, and
  draft generated output.
- `tasks/` owns approved outcomes, handoffs, planning, and completion evidence.

Do not copy source PDFs, full books, private conversations, credentials, or
unnecessary personal data into the repository.

## Task handoffs and approval

Create or change task files when requested or when executing the assigned task.
Keep requirements high level. Put substantive background, references, known
facts, open questions, expected outputs, and scope before any execution plan.

Each task must remain understandable if its execution plan is deleted.
Shared background belongs in the parent or maintained documents and is
explicitly referenced by children.

When an execution plan is requested, use `## Execution plan`, followed
immediately by `Status: Draft` or `Status: Approved`. Explain the design or
research approach before listing steps. End with these sections in order:

- `### Implementation decisions and open questions`
- `### Documentation`
- `### Task checklist`
- `### Requirement verification`
- optional `### Additional implementation verification`

Obtain approval before executing a new task's proposed plan. Do not ask again
for an already approved, unchanged plan. Task creation alone does not authorize
research execution.

Keep unresolved requirement questions separate from local research choices.
Do not resolve questions that change scope or required outcomes without owner
approval. Explain a material boundary change and stop before crossing it.

Update task checklists during work. Add `## Implementation Notes` only after
execution begins and immutable `## Completion Notes` after completion. Put
later corrections under `## Post-completion follow-up`.

The Strategy pilot has a human checkpoint before broader work begins.
Manual checks concern interpretation, clarity, realism, and judgment;
deterministic behavior, links, and runnable-example checks should be automated.

## Writing and verification

Consumer guides serve developers applying the material. Development pages
serve contributors maintaining the research or delivery system. Do not make
consumer guidance depend on tasks, internal progress, or unreviewed claims.

Use the smallest useful page structure; not every topic needs every heading,
diagram, code sample, or comparison. Link one maintained explanation rather
than creating several competing copies.

Keep examples honest about what they prove. When asserting executable behavior,
run the relevant example or test. Do not present an unrun sketch as verified
code, and do not introduce a framework merely to host a small example.

Use `rg` for local search. Check touched local links, source locators, scope,
claim status, and Git diffs before handoff.

Create commits only when requested. Publishing or sending repository content
requires explicit authorization. Stage only work belonging to that request.