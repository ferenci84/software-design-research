# Project Charter

## Purpose

Help developers establish and evolve software designs together with AI that
remain maintainable by humans. Provide developers and AI with shared design
principles and knowledge grounded in established literature.

## Audience

The primary readers are developers who design, implement, review, maintain, or
evolve software, including developers collaborating with AI.

The same reader may act as a learner, architecture decision maker, code
reviewer, maintainer, or author of new material. AI should be able to work from
the same knowledge rather than an unrelated collection of prompt instructions.

## Intended qualities

- Human-centered explanations that people can understand and use directly.
- Designs whose behavior, ownership, assumptions, and changes can be reviewed
  by humans.
- Less unnecessary or redundant implementation, without confusing fewer lines
  with less conceptual complexity.
- Explicit relationships between design goals, principles, paradigms, patterns,
  and language-specific forms.
- Concrete examples where they help readers decide or understand.
- Evidence that can be inspected and challenged.
- Material that remains useful without access to an originating project or
  private conversation.
- AI-accessible organization derived from maintained human-readable sources.

These qualities guide research and review. They are not a numerical scoring
formula or a requirement to add the same sections to every page.

## Agreed direction

Begin with established principles and documented patterns. Project-specific
experience may later illustrate, test, or challenge them, but it is not the
primary foundation.

Organize the material above the pattern level. Developers need to understand
what they are optimizing, what varies, which constraints matter, and why an
option fits. A catalog of names cannot provide that alone.

Study semantic ideas across paradigms and languages. Objects, functions,
closures, modules, and data types may serve related roles, but similar code
shape does not settle behavioral equivalence.

Support human–AI development deliberately. AI should help expose viable and
workable alternatives that a person can choose and review. The project is not
primarily an autonomous architecture selector.

Write for people first. Machine-oriented summaries, retrieval inputs, or
system-message resources may later be derived from reviewed material. Their
composition order must not diminish the importance of AI collaboration.

## Scope

The initial emphasis is on design decisions within and between small and
medium software components: abstraction boundaries, state, effects, behavior
substitution, extensibility, composition, dependencies, and comprehension.

Larger architecture methods are relevant when their reasoning can be applied
proportionately. Distributed systems, deployment architectures, and enterprise
patterns are useful sources but do not define the initial scope.

The initial program includes:

- a bounded Strategy pilot;
- foundational principles and decision lenses;
- paradigm and abstraction comparisons;
- human comprehension and review;
- established pattern comparisons;
- a proportionate decision process;
- human–AI collaboration using the shared knowledge.

Evidence and source practices apply across every subject. Repository
organization is enabling work, not a research topic.

## Non-goals of the initial program

- Invent a new taxonomy of patterns before examining established work.
- Promote one recent local design as a general architectural truth.
- Reimplement every existing pattern catalog.
- Make all paradigms or languages appear interchangeable.
- Maximize abstractions, extension points, or named patterns.
- Require exhaustive comparison when only one option is viable.
- Build a website, MCP service, vector database, prompt library, article series,
  or book before the knowledge and reader workflow are tested.
- Claim that shared material already improves AI outcomes.

## Current state

The repository contains a research foundation and handoffs. It does not yet
contain a completed handbook, a validated set of pattern comparisons, or
evidence that a particular AI workflow improves design quality.

The first research result should be a Strategy study that connects a real
choice to principles, paradigm-specific representations, and a useful human
review. Broader work follows a review of that pilot.

## Open owner decisions

- License for original prose, original examples, and any generated
  distributions.
- Initial implementation language or languages for the pilot.
- The final public name and eventual publication format.

These are not reasons to omit research background. They must be resolved only
when the next work actually depends on them.

## Further reading

- [Conceptual framework](development/conceptual-framework.md)
- [Research agenda](development/research-agenda.md)
- [Evidence and review](development/evidence-and-review.md)