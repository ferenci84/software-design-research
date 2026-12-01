# Evidence and Review

This is shared contributor guidance. Evidence work belongs inside every
research assignment; it is not a separate research topic or an after-the-fact
approval service.

## Start from a question

Record the decision or uncertainty before collecting material. A familiar
pattern name is not a sufficient question.

Examples:

- What needs to vary: behavior, representation, operations, or ownership?
- What can be understood locally, and what requires global context?
- Which claim concerns semantics and which concerns reader experience?
- What evidence would distinguish viable alternatives?

## Prefer attributable sources

Use original papers, author material, books through legitimate access,
maintained official documentation, and inspectable implementations.
Secondary explanations may help discover or challenge an idea. Trace
foundational claims to their original source when practical.

Authority and evidence type differ. A book can define terminology without
proving a comprehension claim experimentally. A controlled study may apply to
a narrow population or task. An author's talk can be valuable design
experience without being a universal result.

## Source records

Use a stable source ID in `sources/source-register.md`. Record:

- title, author or organization, publication or edition when established;
- original URL, DOI, repository revision, or other stable identity;
- the exact portion used: section, page, figure, timestamp, or commit;
- access date and access limits;
- source type and the role it plays in this investigation;
- which claim or question it supports;
- reuse terms when copying is proposed.

Keep source access distinct from review:

| Status | Meaning |
|---|---|
| Lead | Potentially relevant identity or locator; not yet checked |
| Landing checked | Official landing page, metadata, or abstract inspected |
| Passage checked | Specific original passage inspected and located |
| Full work reviewed | The work was read for the stated research scope |
| Blocked | Access failed or the needed material is unavailable |
| Superseded locator | Original identity retained; replacement route documented |

A successful fetch does not imply full review. A failed fetch does not imply
the source does not exist. Do not turn a website's current date into an old
paper's publication date.

## Claim status

Separate:

- **Source claim:** what a specific author says, within that author's scope.
- **Observation:** behavior directly seen in an implementation or exercise.
- **Synthesis:** a conclusion relating several sources.
- **Hypothesis:** an explanation or proposed generalization still to test.
- **Recommendation:** advice under explicit conditions.
- **Decision:** an owner-approved choice for this project or one case.

Established pattern and validated recommendation are different descriptions.
Do not rate the GoF Strategy pattern as unestablished merely because a new
comparison page is unfinished. Instead distinguish the source pattern from
the maturity of this repository's interpretation.

## Synthesis and disagreement

Represent important disagreement fairly. Identify different definitions,
problem scales, language assumptions, quality priorities, and evidence.
Do not silently blend incompatible positions into a supposed consensus.

For example, claims about deep modules and claims about small functions may
use different units of analysis. Investigate the assumptions before declaring
one principle superior.

## Established sources versus local experience

Begin with documented principles and patterns. A local implementation may later
serve as a case or counterexample. It does not become an independent known use
because it was rewritten several ways.

The project is not mining one recent conversation for new pattern names.
Process observations can inform questions such as visibility and review effort,
but source-supported research must carry the explanation.

## Examples and executable evidence

Keep the behavioral problem consistent across representations. Do not make one
design look better by giving it fewer requirements.

Distinguish:

- illustrative pseudocode;
- runnable examples;
- measured experiments;
- production cases.

Run examples that are claimed to work. Use the smallest reliable check for the
behavior being claimed, including meaningful integration where a real boundary
matters. Do not add a large harness to a trivial comparison.

An example can show that a closure and an object preserve selected behavior.
It cannot establish universal equivalence across identity, effects,
concurrency, or all extension mechanisms.

## Human review

Manual checkpoints should concern questions that need human judgment:
clarity, credibility, relevance, fair comparison, realistic constraints, and
whether a person can choose and review an option.

Deterministic facts such as working links, example results, supported commands,
and consistency between files should be checked automatically where practical.
Do not ask a person to certify something already established by a deterministic
test.

Independent review is valuable when interpreting a contentious idea. Do not
claim an AI reviewing its own output is equivalent to independent human
validation.

## Licensing and retention

Write original summaries and examples. Link rather than copy full papers,
books, diagrams, or repositories without verified permission. Record terms for
the exact work when reuse is proposed; do not infer them from the host domain.

Raw downloads, caches, intermediate extraction, private notes, browser traces,
and generated comparisons belong under ignored `artifacts/`.

Retained source notes should preserve the citation and relevant interpretation,
not reproduce a full work. Initial licensing for this repository's original
material remains an owner decision.

## Acceptance and future formats

A reviewer should be able to find the support for important claims, understand
the scope of examples, and distinguish conclusions from open questions.

Machine-readable cards or prompts must preserve source identity, uncertainty,
applicability, and important conditions. Their compactness does not justify
turning conditional advice into rules.

No fixed number of sources, code listings, diagrams, or counterexamples makes
a weak conclusion sound. Choose evidence proportionate to the claim.