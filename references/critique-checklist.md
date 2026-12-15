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
- Themes, not an annotated list. Each theme ends with the gap it exposes.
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
