# Chapter 2: Literature Review

In project mode the review covers the problem literature and the related systems and technologies. It motivates the build and positions the system. It does not state a research gap, and it does not present the solution or the method.

## Structure

1. **2.0 Introduction.** The themes, what each supports (an objective or a design constraint), the kinds of source used (mark preprints, vendor and network-provider pages), and one honest sentence on how each theme ends.
2. **Themed sections.** One theme per build objective, plus constraint and tools themes (below). Each theme: define the scope; compare what the sources did and found, with sample, setting and conditions; say what the sources leave open for this project; end with what that means for building or testing the component ("Objective 4 will therefore be judged on transcripts of the unit's own lectures").
3. **Existing tools and systems.** Research systems and the tools students use today.
4. **Positioning and summary.** A comparison table, a technology-options table and a mapping paragraph (below).

## Coverage map

List the objectives first. Give each at least one theme. A missing component (note generation, input extraction) is the most common finding.

- Problem and user practice: local studies first, then a source on how students actually use the materials (past papers, notes), not only a general learning-science paper.
- Each processing component: input extraction (OCR, PDF layout, multimodal page reading), topic grouping of short texts, speech recognition (domain vocabulary, local accents, classroom noise, code-switching and low-resource languages), retrieval (sparse, dense, on noisy transcripts), generation (summarisation, faithfulness and hallucination, retrieval-augmented generation).
- Constraint rationale: every design constraint stated in Chapter 1 (for example transcription on ordinary processors) has a theme on efficient or distilled models. Say that the cited speed figures are relative and that real timing is a Chapter 3 measurement.
- Tools in use today: lecture-capture platforms with search, transcription services, general AI assistants, source-grounded notebook tools, and the channels in the student's own setting (for example Google Meet, WhatsApp, the national research and education network's web conferencing). State what each does and does not do for the project's task. Mark vendor statements as vendor statements, give a retrieved date, and note that tools may have changed. Check what the unit's lecturer and students actually use, and leave that to Chapter 6 if you cannot cite it.
- Recency: a visible share of the evidence from the last three to five years. Search again if most sources are older.
- Technologies the build actually uses (read the repo stack). Review each, or say in the chapter that Chapter 3 justifies the choice against the options reviewed, and record the justification in the Chapter 3 carryover note.

## Tables

- **Comparison of existing tools against the proposed system**, on the capabilities the system is meant to provide. Write "Not described" when a source does not mention a feature, and say in the text that this does not mean the product lacks it. Add the proposed system as the last row ("Planned").
- **Technology options per component**: options reviewed, with citations, and a consideration for this project. Do not select. State that Chapter 3 selects and justifies.
- Number and caption each table above it, cite it in the text, and keep it on one page.
- Do not use a "key finding / limitation" table of papers. That is research-paper framing.

## Positioning paragraph

Say what existing tools do and that a student can combine some of them by hand. Then say what the sources and tool descriptions reviewed do not show: the specific combined workflow. Qualify with "in the sources reviewed", and say whether the system is also hosted. Do not write "no system does X". Whether the linked workflow helps beyond what students can assemble is what the evaluation objective tests. Close with a paragraph mapping every theme to an objective or constraint, and say which later chapter owns the rest (design in Chapter 7, measures and targets in Chapter 3, which channels students use in Chapter 6).

## Thresholds

When sources give numeric thresholds (for example word error rates at which transcripts stop being useful), write one sentence linking them to the Chapter 3 target. Say what each source measured (reading transcripts versus retrieval), that the tasks differ from the project's, and that the figures guide the choice and do not fix it. If a target is already set elsewhere, check where it falls against the thresholds.

## Absence and search statements

- "The sources reviewed do not report X" must be true of every source in the chapter. Before writing it, re-read the tools section and state what the nearby sources did. Narrow the absence to the exact missing item (for example "retrieval accuracy of BM25 or embedding methods on lecture transcripts with recognition errors").
- Before any "no source found" statement, run a fresh search. Report it as a deliberate transparency note: where, on which date, with which terms. Put the evidence first and the search note after it. Keep the exact queries in a search log outside the proposal and rerun any query that was rate-limited.
- Do not write what datasets or populations a paper used unless you read its methods. If the full text is closed, say only what the abstract says.

## Source verification routine

1. Look up each reference in Crossref (DOI, authors, year, venue, volume, pages). Read the abstract or full text for every figure you quote. Prefer the publisher or proceedings page when aggregators disagree (online year versus print year, page ranges).
2. Open full text where possible (arXiv, ACL Anthology, PMLR, NeurIPS, NIST) and re-read the sentence behind each finding. Hedge what the authors hedge.
3. Credit each source only with what it studied. A narrow sample is not evidence about students in general.
4. Mark preprints and vendor pages in the text.
5. Check that links resolve. A 403 from doi.org is usually a bot block.
6. Tell the student which sources are new and which citation, if any, you checked only from memory or could not confirm.
7. After editing, cross-check every in-text citation against the reference list in both directions, and alphabetise letter by letter.

In Chapters 1 and 3 do not add sources the user did not ask for; hedge instead. Chapter 2 is where sources are found and added.
