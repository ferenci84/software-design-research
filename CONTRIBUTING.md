# Contributing

Contributions should help a developer reason about a real design decision,
understand an established idea, or review an implementation with an AI
collaborator.

## Read first

Start with the [charter](docs/project-charter.md), then the relevant assignment.
Use the [evidence and review guide](docs/development/evidence-and-review.md)
throughout the work.

The repository is starting with a Strategy pilot. Broader research should use
its reviewed findings and writing feedback instead of independently inventing
several incompatible frameworks.

## What makes a useful contribution

A useful page connects a developer's problem to design knowledge and a concrete
way to assess an option. It should make clear which parts come from a source,
which are the author's synthesis, and which remain uncertain.

An established label is not sufficient justification for applying a pattern.
An attractive class diagram is not evidence that a functional alternative
preserves the same semantics. A successful test does not establish readability.
A reader's preference does not establish a universal architectural rule.

These distinctions should help the writing, not become boilerplate that
overwhelms every page.

## Where contributions belong

| Contribution | Location |
|---|---|
| Bibliographic information and access status | `sources/source-register.md` |
| Original source-specific analysis | `sources/notes/`, when substantive |
| Research synthesis and unresolved questions | `docs/research/`, as produced |
| Reviewed explanations for people applying the knowledge | `docs/guides/`, as produced |
| Contributor process and conceptual organization | `docs/development/` |
| Small original runnable examples | `examples/`, when useful |
| Raw downloads and scratch work | ignored `artifacts/` |
| Work authorization, planning, and evidence | assigned task files |

Do not create all possible directories or topics ahead of useful content.

## Review a contribution

Review the question answered, source support, paradigm assumptions, actual
behavior, expected change direction, and the reading effort imposed on a person.
Consider whether a simpler representation answers the same problem.

Prefer focused changes whose reasoning can be followed. Add explanations where
the decision depends on assumptions; do not fill mandatory prose templates
where a smaller page is sufficient.

Examples claimed to run should be executed. Local links and references should
be checked. Manual review should focus on judgment, not repeat a deterministic
test procedure.

## Source material and license

Link and cite original sources. Public availability alone does not establish
permission to copy them. Keep permissions attached to the exact material, not
to a domain or the repository as a whole.

The owner has not yet selected a license for original repository material.
Do not add a license or import third-party text or examples under assumed terms.

## Proposing further work

The [research agenda](docs/development/research-agenda.md) retains possible
directions. Optional publishing, prompt packs, retrieval services, articles,
and books are not prerequisites for the initial research.

Use the assigned task's references and expected outputs to continue without
access to an earlier conversation. If an execution plan is needed, propose it
for approval before execution.