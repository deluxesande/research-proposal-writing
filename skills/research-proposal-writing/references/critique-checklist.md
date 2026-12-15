# Critique checklist (run on every chapter)

Use this when reviewing any chapter, not only Chapter 1. These checks come from real review rounds on the Rin proposal. Report each finding with location, why it fails, and a concrete fix, ranked critical, major or minor.

## Every chapter
1. **Repetition between sections.** The same finding or citation must not appear in two sections (for example background and problem statement). Keep the evidence in the earlier section and let the later one state its own point.
2. **Vague words.** Flag "working", "relevant", "first results", "efficient", "better", "user-friendly" and similar. Either define them (a count, a comparison, a check) or drop them. Say "first three results", not "first results".
3. **Attributions.** Re-check every figure and every "source says" claim against the source (full text or abstract) before it stays. Separate what the source found from what the project infers: write inferences as the project's own reasoning ("it is reasonable to expect"), not as the paper's finding. Do not stretch a narrow sample (for example students with disabilities) to a general claim.
4. **Hedging and presupposition.** Hedge uncited claims ("may"). Never presuppose a result ("improves", "reduces", "solves"). Significance says "may help", not "shows" or "adds evidence".
5. **Promises with no owner.** Every promise ("will check", "will compare") needs an objective, a method, or a deliverable that owns it. Flag deliverables listed as "will deliver" that nothing later delivers.
6. **Invented numbers.** No target, sample size, cost or date without a source, a pilot, or the student's own decision. Chapter 1 objectives use plain actions with a "judged by" clause; numbers and their basis go in Chapter 3.
7. **Two ideas in one sentence.** Split sentences that carry a finding and its caveat. Write the caveat as its own sentence.
8. **Terminology.** One term per concept across chapters (project, not study, except the template heading). A constraint such as CPU-only must be explained where it first appears or left out.
9. **Template and format.** Headings and numbering match the Chuka guideline; prose follows `references/prose-style.md`; references are APA with italics and en dash page ranges; cover page follows `references/pdf-output.md`.

10. **Parallel structure.** If most objectives (or sections, or requirements) carry a "judged by" clause or a criterion, every one must. Flag the odd one out, including the evaluation objective ("judged by comparing recovery time and accuracy with and without Rin").
11. **Terms used before they are explained.** Any measure in an objective, question or problem statement (accuracy, recovery time, relevance) needs a one-phrase in-place explanation at first use, or a definition section. Example: "accuracy (how fully the student's answer matches the lecturer's recorded explanation)".
12. **Dangling references after a cut.** When evidence is moved to another section, check that the later section still introduces what it refers to ("the sources a student turns to instead" needs "such as the internet, friends, lecturers and books" or "other sources").
13. **Stacked hedges.** One hedge per claim. "It is reasonable to expect that ... may" becomes "... may".
14. **Design rationale.** A one-line rationale in Chapter 1 (for example ordinary processors) is fine, but Chapter 3 or 7 must confirm it. Flag it if nothing later owns it.
15. **Saying a comparison twice.** An objective should state the comparison once ("compared with" or "judged by comparing", not both). Put the explanation of a measure in parentheses at its first use in the chapter (often the problem statement), not repeated inside the objective.

## Chapter 1
- Aim verbs each map to objectives (design and build to the build objectives, evaluate to the evaluation objective). Drop vague modifiers such as "working" or keep them only as a deliberate commitment.
- Every quality word in the Aim ("relevant") is defined by an objective criterion.
- Each objective has a "judged by" clause whose scope is clear. The integration objective says "from upload to retrieval without manual steps between components", and correctness is judged by the component objectives.
- A requirements objective may bundle two questions. Split it only if the supervisor wants one idea per objective.
- Significance explains why the work matters in the setting (connectivity, modest hardware, shared past papers and recordings) and who else could adapt it, using hedged wording.

## Chapter 2 (Literature Review)
- Themes, not an annotated list. Research mode: each theme ends with the gap it exposes. Project mode: each theme ends with its implication for the component.
- Covers the problem literature and related systems and technologies (lecture capture, speech recognition, retrieval, past-paper tools).
- Every source verified (authors, year, venue, volume, pages, figures). No source the student did not ask for without saying so.
- Support for the hedged claims left uncited in Chapter 1 is placed here.

## Chapter 3 (Methodology)
- Development approach (prototyping or Agile) with a reason, tools, and evaluation method.
- Targets with their basis, test-set sizes, who scores what against which rubric, test choice and significance level, variables, and consent and ethics steps all live here.
- Each Chapter 1 objective has a method, data, and a measure here. Flag orphans either way.

## Chapter 4 (Resources and Budget)
- Every cost has a source or is marked to confirm. No invented prices. Hardware, software, data, cloud and participant costs are covered, and free or university-provided resources are named.

## Chapter 5 (Time Plan)
- Gantt chart at the granularity the supervisor wants. Tasks trace to the objectives. Includes review buffers, the survey and evaluation windows, and approvals lead time.

## Chapter 6 (Investigation, Analysis, Requirements)
- Methods match Chapter 3. Findings come from the actual investigation, not assumptions. Gaps in the current system lead to functional and non-functional requirements, each traceable to an objective.

## Chapter 7 (System Design)
- Each design element (process flow, interface, database, other models) traces to a requirement. Introduction states why design matters. Diagrams are labelled and cited in the text.

## Cross-chapter
- Aim, objectives, methods, requirements and design use the same terms and the same scope. Nothing appears in a later chapter that Chapter 1 did not introduce, and nothing in Chapter 1 goes unowned later.

## Added after the Chapter 2 review rounds
16. **Objective-to-theme coverage.** Every build objective (extraction, transcription, notes, retrieval, integration, evaluation) has a literature theme, and the closing mapping paragraph names it. Missing components such as note generation or input extraction are the usual gap.
17. **Constraint support.** Any constraint asserted in Chapter 1 (CPU-only, offline, modest hardware) is supported in Chapter 2 or flagged as a Chapter 3 measurement.
18. **Current tools.** The review names what a student can already use today and says what each does and does not do for the project's task. A gap claim that ignores these will be challenged.
19. **Recency.** Count sources from the last five years. If most are older, search again.
20. **Cross-references.** Every "Section 2.x supports ..." sentence names the section that actually discusses it. Re-read the sentence against the section after any edit.
21. **Credit scope.** Each source is credited only with what it covered. Group citations ("studies describe how ...") must fit every source in the group.
22. **Uncited reasoning.** A general claim (for example technical vocabulary is hard to recognise) gets a source or is written as the project's own reasoning.
23. **Local-language and accent coverage.** Where the setting is multilingual, cite a source or state plainly that none was found and where it is handled.
24. **Threshold link.** Numeric thresholds in sources are tied to the Chapter 3 target in one sentence.
25. **Objective wording check.** If Chapter 2 commits Chapter 3 to a check (for example note fidelity), confirm the Chapter 1 objective's "judged by" clause covers it, or tell the student.
26. **Project, not research paper (Chapter 2).** No research-gap framing or findings-and-limitations table. Themes end in design implications, the chapter ends with a tools comparison and a technology-options table, and the technologies the build uses appear in the review or are flagged for Chapter 3.
27. **Chapter 1 claims with no Chapter 2 owner.** List every hedged, uncited claim in Chapter 1 (for example recording distance or classroom noise) and confirm Chapter 2 supports it or the chapter says so.
28. **Tool actually used.** Compare the README or repo stack with the technology options reviewed (for example Vosk versus Whisper). Every tool the build uses is reviewed or flagged for Chapter 3.
29. **Table layout.** Tables stay on one page (keep rows together), captions sit above, entries use "not described" for features a source omits, and the compile has a List of Tables.
30. **Reference order.** Alphabetise letter by letter (Yan before Yang) and cross-check every in-text citation against the list in both directions.
31. **APA et al.** Three or more authors become "et al." from the first in-text citation (two authors stay "A and B"). Search the draft for every "X, Y and Z (" pattern.
32. **External reviewer comments.** Check them against the current file before acting. Reviewers often read an older draft. Reject advice that conflicts with project mode (research-gap framing, "no system does X" claims) or the Chapter 1 boundary, and verify claims about truncated URLs against the PDF link and layout text.
33. **Hosted versus local.** Read the repo stack before writing significance or review text. State plainly which parts run locally and which call hosted services. Do not criticise other tools for needing a connection if the system needs one too, and do not claim the whole system runs on modest hardware if only one component does.
34. **Build objective ownership.** The Aim's "build" verb needs an objective that owns the app, backend and integration, with a pass condition a student can see (for example completing the flow on a phone).
35. **Page size.** Match the page size of the earlier chapters (A4 for the Chuka chapters) so the files combine cleanly. Check with `pdfinfo`.
36. **Tool choice parked in Chapter 3.** If Chapter 2 does not review a tool the build uses, say so in the chapter and write the justification list into the Chapter 3 notes.
37. **Dataset or scope claims about a source.** Do not write what datasets a paper used (for example "tested on tweets") unless you read the methods. If the full text is paywalled, say "evaluated on general text collections" from the abstract, or cite only what the abstract states.
38. **Overclaiming absence.** "Not reported in the sources reviewed" must be true of every source in the chapter. Re-read the tools and systems section before writing an absence claim about retrieval, summarisation or transcription. State what each nearby source did (for example Miller took transcripts as text) and narrow the absence to the exact missing item. Run a fresh search before any "no source found" statement and name where you searched.
39. **To-do phrasing.** Search for "needs to", "has to be", "therefore needs" in chapter prose. Write what the next chapter does ("Chapter 3 sets ...").
