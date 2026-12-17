# Critique checklist

Run on every chapter before handing it back, and on every review. Report each finding with location, why it fails, and a concrete fix, ranked critical, major or minor.

## Every chapter
1. **Repetition.** The same finding or citation appears once. Later sections refer back to it.
2. **Vague words.** Define or drop "working", "relevant", "efficient", "better", "user-friendly". Say "first three results", not "first results".
3. **Attributions.** Every figure and "source says" claim re-checked against the source. Separate what the source found from the project's own inference. Do not stretch a narrow sample into a general claim.
4. **Hedging.** Hedge uncited claims once. Never presuppose a result.
5. **Promises with owners.** Every promise ("will check", "says so if nothing matches") sits in an objective, method or deliverable. Every deliverable promised is delivered later.
6. **Numbers.** No target, sample size, cost or date without a source, a pilot, or the student's decision. Chapter 1 has none; Chapter 3 sets them with their basis.
7. **One idea per sentence.** Split a finding from its caveat.
8. **Terminology.** One term per concept across chapters ("project", not "study", except the template heading). A constraint is explained where it first appears or omitted.
9. **Template and format.** Headings and numbering match the guideline; prose follows `references/prose-style.md`; APA with italics and en-dash page ranges; three or more authors "et al." from the first citation; references alphabetised letter by letter; in-text citations and list cross-checked both ways.
10. **Parallel structure.** If most objectives (or requirements) have a "judged by" clause, all do, including the evaluation objective.
11. **Terms at first use.** Any measure in an objective or the problem statement has a few words of explanation at first use (recovery time, recovery accuracy, explanation recovery).
12. **Dangling references after a cut.** Moved evidence leaves no "the other sources" with nothing before it.
13. **Stacked hedges.** One per claim.
14. **Design rationale.** A rationale stated in Chapter 1 (for example ordinary processors) is owned and confirmed in Chapter 3 or 7.
15. **Comparisons stated once.** An objective states a comparison once.
16. **To-do phrasing.** Search for "needs to", "has to be", "therefore needs". Write what the next chapter does.
17. **Hosted versus local.** Claims about connectivity, offline use, hardware and cost match the stack. Do not criticise other tools for needing a connection if the system needs one.

## Chapter 1
- Aim verbs map to objectives (design and build to the build objectives, evaluate to the evaluation objective). No vague modifiers.
- Every quality word in the Aim ("relevant") is defined by an objective criterion.
- One objective owns the app, backend and integration with an observable pass condition. Integration criterion: from upload to retrieval without manual steps between components.
- Each criterion covers all the objective promises (transcripts and notes; questions and topics; correct passage and the no-match behaviour).
- The evaluation objective holds at small scale and reports descriptively. No significance test implied.
- 1.2 is an observed difficulty with a hedged consequence, not a list of research unknowns. 1.4 claims only what an objective measures.
- Deliverables are listed in 1.3. Terms such as "approved" and "permitted" are explained.
- Template headings exactly; nothing added after 1.4.

## Chapter 2
- Every build objective has a theme, and the mapping paragraph names it. Constraints stated in Chapter 1 have a theme or a Chapter 3 flag.
- Project mode, not research paper: no research-gap framing, no findings-and-limitations table. Themes end in implications. The chapter ends with a tools comparison and a technology-options table.
- Tools in use today are covered, including the channels in the student's setting, with "Not described" where a page is silent and vendor statements marked.
- Technologies the build uses are reviewed or flagged for Chapter 3 justification.
- Recency checked. Local-language and accent coverage cited, or a dated search note. Absence claims narrowed and true of every source.
- Each source credited only for what it covered. Dataset or sample claims only from what you read.
- Thresholds linked to the Chapter 3 target. Chapter 1 claims with no owner traced.
- Preprints and vendor pages marked; retrieved dates; every link resolves.
- Cross-references name sections that actually discuss the point. Tables on one page, captioned above and cited.

## Chapter 3
- Development approach with a reason, and tools. Justification for every tool, including those Chapter 2 did not review.
- Each Chapter 1 objective has method, data, measure and scorer. No orphans either way.
- Targets with basis, test-set sizes, rubric and scorers, comparison condition, test and tails, processing-time criterion, note-fidelity check, language and noise risks, permissions and ethics.
- Everything parked in carryover notes is placed here.

## Chapters 4 and 5
- Every cost has a source or is marked to confirm; owned, free and paid items separated; hosted-service estimates show their assumption; arithmetic correct.
- Gantt chart at the supervisor's granularity, labelled as a figure. Tasks trace to objectives. Review buffers, survey and evaluation windows, approvals lead time.

## Chapters 6 and 7
- Use the section headings and checks in `references/chapters-6-7.md`. In Chapter 6, distinguish evidence about current practice from assumptions and design decisions. Trace each requirement to its basis, objective and acceptance check. In Chapter 7, follow a representative task through the process flow, interface and data model. Check relevant failure paths and consistency with Chapter 6.

## Cross-chapter
- Aim, objectives, methods, requirements and design use the same terms and scope. Nothing later that Chapter 1 did not introduce; nothing in Chapter 1 left unowned.
- Page size and numbering consistent for merging (see `references/pdf-output.md`). Single reference list at the end.
