# Chapter 2: Literature Review

## Purpose

Synthesize the most relevant prior work, critique its methods/limitations, and make the study's gap easy to verify. The chapter should end with an explicit gap/niche or conceptual framework that the research questions address.

## Structure

1. **Introduction to the chapter** - state the themes and search scope (databases, keywords, date range, inclusion criteria if appropriate).
2. **Thematic review** - 2-4 focused themes, ordered around the research problem, not chronological summaries.
   - Each theme: define scope -> summarize common approaches/representative studies -> compare mechanisms, assumptions, datasets, and failure modes -> state the limitation relevant to the study -> transition toward the gap.
3. **Conceptual/theoretical framework** (if applicable) - define constructs and relationships or the system pipeline concept used by the study.
4. **Research gap and summary** (research mode; in project mode use the tools comparison and technology-options tables described below) - synthesize what remains unresolved and how this study addresses it; link to the research questions.

## Literature matrix

Use a working table before drafting:

| Theme | Source (Author, Year) | Problem/Context | Method/Data | Key Finding | Limitation / Gap | Link to RQ |
| --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... |

## Evidence rules

- Prefer peer-reviewed papers, reputable reports, and primary sources; use official documentation for technical tools when needed.
- Cover the strongest and most recent directly relevant work plus seminal foundations.
- Every in-text citation must appear in the APA reference list, and vice versa.
- Never invent references, DOIs, sample sizes, or findings.
- Do not claim "no study has done X" unless you state the search scope and date or soften to "few studies have..." with evidence.
- Summarize findings accurately; do not cite a paper for a claim it does not support.

## Checks

- Themes are organized around the problem/research questions, not one-paragraph-per-paper.
- Each theme contrasts approaches and names limitations tied to this study.
- The gap follows logically from the reviewed evidence.
- The gap is one the study can actually address within scope.
- Terminology matches Chapter 1 and Chapter 3.
- APA citation/reference consistency is checked.
- The chapter does not present a solution or methodology; it motivates them.

## Project-mode coverage map (from the Rin Chapter 2 review rounds)

In project mode the review must back every build objective, not only the problem. Before drafting, list the objectives and give each at least one theme; an objective with no theme is the most common review finding. Typical themes for a pipeline system (adapt to the project):

- Problem and user practice: how the target students use the existing materials, with the local (Kenyan or institutional) studies first and a source on how students actually use the material (past papers, notes), not only a general learning-science paper.
- Each processing component: input handling (OCR, PDF layout, topic or classification of short texts), speech recognition (domain vocabulary, local accents, code-switching or low-resource language), retrieval (sparse, dense, on noisy transcripts), generation (summarisation, faithfulness and hallucination, retrieval-augmented generation).
- Constraint rationale: any design constraint stated in Chapter 1 (for example CPU-only, offline) needs its own theme on efficient or distilled models, and an honest line that the cited speed figures are relative, with the real timing left to Chapter 3.
- Existing tools and systems: research systems and what students can use today (lecture-capture platforms with search, transcription services, general AI assistants, source-grounded notebook tools). Say plainly what each does and does not do for the project's task, and state the gap as "the sources and tools reviewed do not show X", never "no tool does X". Mark vendor pages as vendor statements and give a retrieved date.
- Recency: aim for a visible share of the evidence from the last three to five years, not only foundational work. Search the current literature for each component.
- Thresholds: when sources give thresholds (for example word error rates), write one sentence linking them to the Chapter 3 target and say they guide and do not fix it.

If a theme has no source (for example code-switching), say in the chapter that none was found and park it for Chapter 3 as a limitation. Do not stretch a loosely related source.

Close with a mapping paragraph: each theme to the objective(s) it supports. Cite the right section for each claim (check that the section named actually discusses what you credit it with). Add a short summary table (source, focus, finding, limitation), labelled and cited in the text.

## Source verification routine

1. Look up every reference in Crossref (DOI, authors, year, venue, volume, pages) and read the abstract (Crossref, OpenAlex, arXiv or Semantic Scholar) for each figure quoted. Trust the proceedings or publisher page over aggregator records when they differ (examples: print year versus online year; page ranges). Note any citation checked only from memory and tell the student.
2. Open-access full text where possible (arXiv, ACL Anthology, PMLR, NeurIPS, NIST). Re-read the exact sentence behind any "finding" and hedge what the authors hedge (for example "variance too large for firm conclusions").
3. Credit each source only with what it studied (sample, setting, population). A narrow sample is not evidence about students in general.
4. Mark preprints and vendor pages in the text. Give vendor pages a retrieved date in APA.
5. Check that links resolve. A 403 from doi.org is usually a bot block, not a dead link.

## Project mode, not research paper (lesson from the guideline review)
The Chuka guideline gives Chapter 2 only the heading "Literature Review", so in a project proposal it reviews related systems and technologies as well as the problem literature, and it ends by positioning the system, not by stating a research gap.
- End each theme with an implication for the design or testing of the component ("the component has to be tested on the unit's own papers"), not "a limitation the literature leaves" or "an open question".
- Do not write "key finding / limitation" tables of papers. Use (a) a comparison of existing tools and systems against the capabilities of the proposed system, with "not described" for features a source does not mention, and (b) a table of technology options per component with a consideration for the project and no selection (Chapter 3 selects and justifies).
- Name the technologies the project actually uses, or say Chapter 3 will justify them. If the build uses a tool with no paper (for example Vosk), cite the tool's documentation or flag that Chapter 3 must justify it against the options reviewed.
- Avoid research-paper phrasing: "this study", "evidence needed", "open question", "no study has".
