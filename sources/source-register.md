# Source Register

Initial register: December 1, 2026.

This is a set of bibliographic starting points, not a completed literature
review. Source IDs remain stable when locators or access status change.

The initial source checks were limited to locating relevant original material
and inspecting selected landing pages or passages. No source below is marked
as fully reviewed for this research program. A task must inspect the original
passage it uses and record a precise locator in its findings or source notes.

Follow [Evidence and review](../docs/development/evidence-and-review.md).
The evidence practices apply within every topic.

## Foundational principles and abstraction

### S01 — Parnas: module decomposition

- David L. Parnas, *On the Criteria To Be Used in Decomposing Systems into
  Modules*, 1972.
- Identity: DOI `10.1145/361598.361623`.
- Route: <https://doi.org/10.1145/361598.361623>.
- Status: bibliographic lead; original full text still needs an accessible,
  verified route for the assigned research.
- Investigate information hiding, likely-to-change decisions, and the
  distinction between a processing-step decomposition and hidden decisions.
- Do not substitute a modern blog's summary for the original criteria.

### S02 — Cook: data abstraction

- William R. Cook, *On Understanding Data Abstraction, Revisited*, 2009.
- Author route: <https://www.cs.utexas.edu/~wcook/Drafts/2009/essay.pdf>.
- Status: original author PDF route checked during initial research; scope
  review and exact passages remain to do.
- Investigate objects versus abstract data types, representation boundaries,
  extensibility, and limits of informal equivalence claims.

### S03 — Hughes: functional composition

- John Hughes, *Why Functional Programming Matters*.
- Author route: <https://www.cse.chalmers.se/~rjmh/Papers/whyfp.pdf>.
- Status: source lead; verify the edition, publication details, and passages
  actually cited.
- Investigate higher-order functions and lazy evaluation as composition
  mechanisms. Separate the paper's claims from later broader FP advocacy.

### S04 — SICP: local state, procedures, and models

- Harold Abelson and Gerald Jay Sussman with Julie Sussman,
  *Structure and Interpretation of Computer Programs*.
- MIT-hosted text route: <https://web.mit.edu/6.001/6.037/sicp.pdf>.
- Maintained adaptation: <https://sicp.sourceacademy.org/>.
- Status: reading leads; distinguish the original Scheme text from later
  language adaptations and verify exact passages.
- Relevant starting points: procedural abstraction and higher-order procedures;
  assignment, local state, environments, and message passing in chapter 3.

### S05 — Liskov and Wing: behavioral subtyping

- Barbara Liskov and Jeannette M. Wing,
  *A Behavioral Notion of Subtyping*, 1994.
- Identity: DOI `10.1145/197320.197383`.
- Route: <https://doi.org/10.1145/197320.197383>.
- Status: original publication lead; acquire and inspect relevant passages.
- Investigate behavioral guarantees and substitution rather than reducing the
  idea to inheritance syntax.

### S06 — Cognitive Dimensions

- Alan F. Blackwell and Thomas R. G. Green, *A Cognitive Dimensions Tutorial*.
- University-hosted route:
  <https://www.cl.cam.ac.uk/~afb21/CognitiveDimensions/CDtutorial.pdf>.
- Status: tutorial route identified; passage-level application and the
  empirical support for proposed architecture lenses remain research.
- Investigate hidden dependencies, viscosity, visibility, role expressiveness,
  premature commitment, consistency, and demanding mental operations.
- Distinguish the notation framework from claims about arbitrary code metrics.

### S07 — Moseley and Marks: complexity

- Ben Moseley and Peter Marks, *Out of the Tar Pit*, 2006.
- Status: bibliographic lead. Locate an author-authorized copy and verify the
  paper's exact state/control distinctions before using them.
- Investigate essential versus accidental complexity and proposed handling of
  state and control.
- The project has not selected the paper's proposed system architecture.

### S08 — Hickey: simplicity

- Rich Hickey, *Simple Made Easy*, 2011 talk.
- Speaker recording route: <https://www.infoq.com/presentations/Simple-Made-Easy/>.
- Status: original-speaker recording lead; cite timestamps after viewing.
- Investigate simplicity, familiarity, convenience, and entanglement.
- Treat the talk as argued practitioner guidance, not a controlled study.

### S09 — Ousterhout: software design

- John Ousterhout, *A Philosophy of Software Design*.
- Author route: <https://web.stanford.edu/~ouster/cgi-bin/book.php>.
- Status: author/publisher lead; select an edition and obtain legitimate access
  before quoting or making edition-specific claims.
- Investigate complexity, deep modules, information leakage, and interface
  burden. Compare units of analysis before contrasting with other advice.

### S10 — Hanson and Sussman: flexibility

- Chris Hanson and Gerald Jay Sussman,
  *Software Design for Flexibility*, MIT Press, 2021.
- Publisher route:
  <https://mitpress.mit.edu/9780262045490/software-design-for-flexibility/>.
- Status: publisher entry inspected; full book not reviewed.
- Investigate composition and additive evolution, with attention to the cost
  of flexibility and the ordinary case.

### S11 — Structured design: cohesion and coupling

- W. P. Stevens, G. J. Myers, and L. L. Constantine,
  *Structured Design*, 1974.
- Status: bibliographic lead; locate the original IBM Systems Journal paper
  and verify definitions and scope.
- Investigate cohesion and coupling without importing every later taxonomy
  under the original authors' names.

### S12 — Wadler: expression problem

- Philip Wadler, *The Expression Problem*, 1998 discussion.
- Status: original discussion lead; locate the original mailing-list record
  through the author's publications or a verified archive.
- Investigate adding variants versus operations while preserving relevant
  properties. Do not equate every extensibility concern with this exact problem.

### S13 — Bernhardt: boundaries

- Gary Bernhardt, *Boundaries*.
- Author/publisher route: <https://www.destroyallsoftware.com/talks/boundaries>.
- Status: original talk lead; verify relevant sections and timestamps.
- Investigate separation of deterministic values/decisions from external
  interaction and effects. Compare with related principles rather than assume
  all architectures should use the same shell.

## Established patterns and their language dependence

### S14 — GoF: Design Patterns

- Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides,
  *Design Patterns: Elements of Reusable Object-Oriented Software*,
  Addison-Wesley, 1994.
- Publisher catalog route:
  <https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610>.
- Status: bibliographic/publisher lead; legitimate book access is needed for
  exact Strategy and other pattern passages.
- Initial use: Strategy intent, collaborators, applicability, and original OO
  form. Later use: State, Command, Decorator, Adapter, Observer, Visitor,
  Interpreter, Iterator, and Null Object-related comparisons where appropriate.
- Do not attribute Null Object as a GoF catalog entry.

### S15 — Norvig: patterns and language features

- Peter Norvig, *Design Patterns in Dynamic Programming*.
- Author route: <https://norvig.com/design-patterns/>.
- Status: author page inspected during initial research; presentation-level
  interpretation remains to do.
- Investigate how language features change the implementation burden and
  expression of patterns. The repository has not validated a blanket claim
  that any paradigm eliminates patterns.

### S16 — Hillside: pattern writing

- Gerard Meszaros and Jim Doble, *A Pattern Language for Pattern Writing*.
- Community route:
  <https://hillside.net/index.php/a-pattern-language-for-pattern-writing>.
- Status: original/community publication lead; verify accessible text and
  attribution before using specific guidance.
- Investigate context, forces, consequences, known uses, relationships, and
  reader-oriented presentation. Use the form selectively rather than require
  every explanation to become a pattern page.

### S17 — Fowler: pattern and refactoring collections

- Martin Fowler, author-maintained catalogs and articles.
- Routes: <https://martinfowler.com/eaaCatalog/> and
  <https://refactoring.com/catalog/>.
- Status: catalog leads; cite individual entries and applicable editions.
- Useful for stable terminology, transformations, and examples of catalog
  navigation. Enterprise scope should not dominate the initial module-scale work.

### S18 — Enterprise Integration Patterns

- Gregor Hohpe and Bobby Woolf, author-maintained site and book.
- Route: <https://www.enterpriseintegrationpatterns.com/>.
- Status: source lead.
- Investigate connected pattern languages and interpretation of forces.
  Integration patterns are neighboring knowledge, not the initial project scope.

## Quality goals and decision processes

### S19 — SEI: Attribute-Driven Design

- Software Engineering Institute, *Attribute-Driven Design Method Collection*.
- Route:
  <https://www.sei.cmu.edu/library/attribute-driven-design-method-collection/>.
- Status: official collection page checked on December 1, 2026.
- It identifies functional requirements, quality attributes, and constraints
  as design inputs. Read a particular method report before claiming its exact
  procedure or effectiveness.

### S20 — SEI: ATAM

- Rick Kazman, Mark H. Klein, and Paul C. Clements,
  *ATAM: Method for Architecture Evaluation*, CMU/SEI-2000-TR-004, 2000.
- Route:
  <https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/>.
- Status: official report page and abstract checked on December 1, 2026;
  full report remains to review.
- Investigate scenarios, risks, sensitivity, and interacting quality goals.
  A lightweight project adaptation must be labeled as this repository's
  synthesis, not as the complete ATAM method.

### S21 — arc42 quality model

- Maintainer site: <https://quality.arc42.org/>.
- Status: maintained reference lead; specific current pages require checking.
- Investigate quality vocabulary, scenarios, and solution approaches. Do not
  treat an organized list of qualities as an empirical ranking.

### S22 — MADR

- Maintained project: *Markdown Architectural Decision Records*.
- Route: <https://adr.github.io/madr/>.
- Status: official overview inspected on December 1, 2026.
- Use for project-specific choices and their rationale. Select the applicable
  template version before using its exact fields.

### S23 — Evolutionary architecture and fitness functions

- Neal Ford, Rebecca Parsons, and Patrick Kua,
  *Building Evolutionary Architectures*; later editions may add authors.
- Status: book lead; verify the chosen edition and source passages.
- Investigate objective checks that protect selected architectural properties.
  An objective check does not establish a human-comprehension claim.

### S24 — Design Practice Repository

- Maintained route: <https://socadk.github.io/design-practice-repository/>.
- Status: project lead.
- Investigate decision-capturing activities and practical architecting guidance.
  Check author, version, and permissions for any reused templates.

## Cases, communication, and neighboring knowledge systems

### S25 — AOSA and 500 Lines or Less

- *The Architecture of Open Source Applications* series.
- Routes: <https://aosabook.org/en/> and
  <https://aosabook.org/en/500L/introduction.html>.
- Status: 500 Lines introduction inspected on December 1, 2026; no chapter
  has been adopted as a reviewed case.
- The small-program volume is a useful candidate for design exercises.
  Distinguish a pedagogical program written for the book from a production case.

### S26 — C4 model

- Simon Brown, author-maintained route: <https://c4model.com/>.
- Status: primary-source lead.
- Investigate diagrams at an appropriate level. Do not require all diagram
  levels or assume that a component picture explains execution.

### S27 — Diátaxis

- Maintained route: <https://diataxis.fr/>.
- Status: primary framework lead.
- Investigate reader needs and separation of tutorials, how-to guides,
  reference, and explanation. Adapt where useful; do not generate empty pages.

### S28 — PatternPedia

- Research project route:
  <https://www.iaas.uni-stuttgart.de/en/projects/patternpedia/>.
- Status: original research-project lead.
- Investigate pattern relations and architecture-knowledge organization only
  if a concrete retrieval or navigation problem arises.

### S29 — Pattern-driven architectural knowledge

- Research lead: <https://arxiv.org/abs/2005.08393>.
- Status: preprint identity lead; verify title, authors, version, methods, and
  original conclusions before using claims from earlier summaries.
- Potential role: evidence about patterns, quality attributes, domains, and
  combinations, not a substitute for reading foundational sources.

## AI collaboration research and comparison products

### S30 — LLMs and software architecture research

- Research lead: <https://arxiv.org/abs/2505.16697>.
- Status: preprint lead; title, authors, inclusion criteria, version, and exact
  findings still require verification.
- Investigate architecture tasks, evaluation gaps, and limitations; do not
  generalize from task performance to human-maintainable outcomes.

### S31 — Prompt patterns and software engineering

- Research lead: <https://arxiv.org/abs/2303.07839>.
- Status: preprint lead; verify bibliography and the scope of any claims.
- Possible later resource for collaboration instructions. Prompt patterns do
  not replace software-design principles.

### S32 — Modern catalogs and AI-facing products

- Routes: <https://www.patterns.dev/> and <https://archpatterns.io/>.
- Status: comparison leads, not adopted authorities or source texts to import.
- Potential role: navigation, presentation, APIs, source traceability, and
  discovery of problems. Claims about corpus size, recommendation quality,
  licensing, or product availability must be checked when relevant.

### S33 — Cloud design catalogs

- Official routes:
  <https://learn.microsoft.com/en-us/azure/architecture/patterns/> and
  <https://docs.aws.amazon.com/prescriptive-guidance/>.
- Status: neighboring reference leads.
- Potential role: applicability and scenario-oriented explanations.
  Cloud deployment advice does not directly settle module-level design.

## Adding sources

Add a source because it helps answer a task question, not to maximize this list.
If a locator fails, retain the bibliographic identity and record the failure
instead of replacing it silently with an unattributed explanation.

Source notes, precise passages, and task findings should carry the detail
needed for a claim. This register should remain an efficient starting map.